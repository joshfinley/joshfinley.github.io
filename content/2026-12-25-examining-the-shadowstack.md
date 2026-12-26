+++
title = "Examining The Shadow Stack"
date = 2026-12-25 22:08:00
aliases = ["/posts/shadow-stack-examination"]

[extra]
header_image = "photos/000042550020.jpg"
header_image_position = "100% 45%"
+++

In my last post on Windows x64 stacks, I posed the challenge of investigating
what happens when you manually recreate a thread's stack under CET.

In this post, we'll simply explore the shadow stack -- examining the user-mode shadow stack first with same-process instrumentation and then with HyperDbg later on. Attempting to examine the shadow stack will turn up some mysteries that are mostly resolved and by the end, the experiment will lead us to stumble into many of CET's intentional design features without ever having to consult a technical reference. Let's get started!

> Note that as outputs were collected over several runs, dynamic values (like addresses) will drift over the length of this post.


---

Let's begin by finding the shadow stack pointer -- and while we're doing that, the stack pointer too. The `rdsspq` [instruction](https://www.felixcloutier.com/x86/rdsspd:rdsspq) can get us the shadow stack pointer, while an ordinary `mov` is fine for `rsp`:

```asm
read_sps proc
	mov [rcx], rsp
	rdsspq rax
	mov [rdx], rax
	ret
read_sps endp
```

With the pointers, we can now investigate the stack contents. For this, it's better to offload the investigation to another thread, otherwise we will interfere with ourselves. Since we're adding another thread, we'll need to be mindful to synchronize access. The following code uses the `read_sps` function in a new thread to get both stack pointers and then pauses to tell the main thread that it's ready for observation:

```C++
extern "C" void __fastcall read_sps(uint64_t** sp_out, uint64_t** ssp_out);

HANDLE g_ev_ready = nullptr, g_ev_release = nullptr;
uint64_t* g_sp = nullptr, *g_ssp = nullptr;

// The observed thread: read the two stack pointers and signal that
// the values are ready for the observer. Wait for the release
// signal before returning.
DWORD observed_thread(void) {
    read_sps(&g_sp, &g_ssp); 
    SetEvent(g_ev_ready);
    return WaitForSingleObject(g_ev_release, INFINITE);
}

int main()
{
    // Create an event for exit synchronization; this lets us clean up
    // the thread properly when we're done
    g_ev_release = CreateEvent(
        nullptr,    // default security attributes
        TRUE,       // not auto-reset
        FALSE,      // initially nonsignaled
        nullptr     // unnamed event
    );
    if (g_ev_release == nullptr) return GetLastError();

    // Create an event for observer synchronization; this lets us know
    // the created thread has completed the stack/shadow stack pointer
    // reads
    g_ev_ready = CreateEvent(
        nullptr,    // default security attributes
        TRUE,       // not auto-reset
        FALSE,      // initially nonsignaled
        nullptr     // unnamed event
    );
    if (g_ev_ready == nullptr) {
        CloseHandle(g_ev_release);
        return GetLastError();
    }

    // Spawn the thread and clean up the event objects if that fails
    HANDLE thread = CreateThread(
        nullptr, 
        0, 
        (LPTHREAD_START_ROUTINE)observed_thread, 
        nullptr, 
        0, 
        nullptr
    );
    if (!thread) {
        CloseHandle(g_ev_ready);
        CloseHandle(g_ev_release);
        return GetLastError();
    }

    // Wait here for the thread's ready signal
    WaitForSingleObject(g_ev_ready, INFINITE);

    // Display the stack and shadow stack pointer values
    // Make sure to use the dereference operator ("*") here
    std::cout << "sp  -> " << std::hex << *g_sp << "\n";
    std::cout << "ssp -> " << *g_ssp << "\n";
    
    // Signal the thread to return, wait for it to complete, and
    // release its handle
    SetEvent(g_ev_release);
    WaitForSingleObject(thread, INFINITE);
    CloseHandle(thread);
    CloseHandle(g_ev_ready);
    CloseHandle(g_ev_release);

    return ERROR_SUCCESS;
}
```

This should output something like:

```
sp  -> 7ff6d2f627e0
ssp -> 7ff6d2f627e0
```


As you might expect, the value at the top of each stack is the same.
This only prints one matching value; not so interesting. Since the goal is to examine the created shadow stack more completely, we need to review the contents at the pointer as well:

```c++
constexpr uint64_t kPage = 4096;

// Return a span of 8-byte words from `ptr` up to the top of its page.
std::span<const uint64_t> window(uint64_t ptr)
{
    const uint64_t page_end = (ptr & ~(kPage - 1)) + kPage;
    return { reinterpret_cast<const uint64_t*>(ptr), (page_end - ptr) / 8 };
}

// Some function to print/display the two spans.
void display(std::span<const uint64_t> ssp_words, std::span<const uint64_t> sp_words);

int main() {
    // the setup code from before
    const auto ssp_words = window(reinterpret_cast<uint64_t>(g_ssp));
    const auto sp_words = window(reinterpret_cast<uint64_t>(g_sp));
    display(ssp_words, sp_words);
    // the cleanup code from before
}
```

`<dbghelp.h>` can also be pulled in to add symbol resolution. As a table:

```
            shadow stack             |                  stack
-------------------------------------+-------------------------------------
observed_thread     00007ff7d1829090 | observed_thread     00007ff7d1829090
BaseThreadInitThunk 00007ffb4ec3dda7 |                     0000000000000000
RtlUserThreadStart  00007ffb50219c6c |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000124
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     00000570fffffb30
                                     |                     000004d0fffffb30
                                     |                     0000005000000050
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     | BaseThreadInitThunk 00007ffb4ec3dda7
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000800
                                     |                     8000000000000800
                                     |                     0000000000000000
                                     | RtlUserThreadStart  00007ffb50219c6c
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000000
                                     |                     0000000000000001
                                     |                     0000008f598ff000
```

Quite the difference, right? But this makes sense -- while the real stack has the responsibility of storing entire frames, the shadow stack only needs to store return addresses. 

---

We just examined the stacks from SSP *upward*. What if we extend the span to include the area just under the shadow stack pointer?

```
set_app_type             00007ffac80b51d3
set_app_type             00007ffac80b52e7
localeconv               00007ffac80be012
recalloc                 00007ffac80b38f7
recalloc                 00007ffac80b38f7
free_dbg                 00007ffac80af4cd
set_app_type             00007ffac80b51d3
set_app_type             00007ffac80b52e7
set_app_type             00007ffac80b529a
set_app_type             00007ffac80b6454
unlock_locales           00007ffac80b42cd
unlock_locales           00007ffac80b4466
unlock_locales           00007ffac80b46cd
recalloc                 00007ffac80b36a9
setsystime               00007ffac8085572
setsystime               00007ffac8085661
RtlWow64SuspendThread    00007ffb5027147a
LdrShutdownProcess       00007ffb5021b304
RtlRaiseException        00007ffb5016b1e7
WaitForSingleObjectEx    00007ffb4d52427f
observed_thread          00007ff6f16e9090   *ssp
BaseThreadInitThunk      00007ffb4ec3dda7
RtlUserThreadStart       00007ffb50219c6c
```

What are these other values doing here? Everything above `WaitForSingleObject` seems
unrelated. If we also add the offset to each symbol, some things clear up:

```
                                shadow stack
                ---------------------------------------------
                <SNIP>
                RtlRaiseException+0x1437     00007ffb5016b1e7
                WaitForSingleObjectEx+0xaf   00007ffb4d52427f
                observed_thread+0x50         00007ff66722b090
                BaseThreadInitThunk+0x17     00007ffb4ec3dda7
                RtlUserThreadStart+0x2c      00007ffb50219c6c
```

While symbol annotations like "`RtlRaiseException+0x1437`" are misleading, `observed_thread+0x50` seems reasonable; viewing it in x64dbg shows that the instruction at that offset is the `lea` after the call to  `WaitForSingleObject` -- right where we would expect it to be:

![x64dbg view of observed_thread](/observed_thread_offset_h50.png)

---

To clear up any lingering uncertainty, we could try to instrument the target thread more aggressively. A potential approach might be:

1. Create `observed_thread` suspended
2. Use `GetThreadContext`/`InitializeContext` to get the shadow stack page
3. Install a vectored exception handler
4. Add a guard flag to the shadow stack page
5. Resume the thread, let it run to its ready signal

The exception handler would watch for access to the shadow stack via the guard page. The exception handler could then shuttle some data to a buffer before replacing the guard and returning.

But this will not work! You can try it for yourself -- the handler won't receive an exception from the shadow stack page. 

To understand why, look at the following kernel code; it represents some of the foundational logic for guard pages and shadow stacks on Windows.

```c
// Inside MiUserFault
bool is_guard = ((uint32_t)protection >> 3) == 2;

bool is_tagged_type1 =
    (access_context & 1) && (*(access_context & ~(uintptr_t)1) == 1);

// Not a guard fault, or a tagged/typed one: defer to normal dispatch.
if (!is_guard || is_tagged_type1) {
    fault_context[0xD] = prototype_pte; // context + 0x68
    return 0xC0000016;                  // dispatch handoff; no local unguard
}

if (!MiAllowGuardFault((void *)access_context))
    goto access_violation;              // 0x14024c54f: STATUS_ACCESS_VIOLATION

// Clear the guard modifier while retaining base protection, then fall
// through to ordinary handling. PTE protection occupies bits 5..9 where
// the guard protection is bit 4
uint64_t protection_bits = (uint64_t)(protection & 0xF) << 5;
const uint64_t keep_other_pte_bits = ~UINT64_C(0x3E0);

if ((pte_value & 0xC00) == 0x800) {    // transition PTE: lock and reread
    transition = MiLockTransitionLeafPageEx(fault_pte, NULL, 0);
    pte_value = *fault_pte;            // original code may apply MiReadPteShadow

    if (transition != NULL)
        transition[2] =
            (transition[2] & keep_other_pte_bits) | protection_bits;

    *fault_pte = (pte_value & keep_other_pte_bits) | protection_bits;

    if (transition != NULL)
        transition[3] &= UINT64_C(0x7FFFFFFFFFFFFFFF);
} else {
    *fault_pte = (pte_value & keep_other_pte_bits) | protection_bits;
}

// MiUserFault then reaches the overflow path, which recognizes the shadow
// stack region and grows it.
NTSTATUS MiCheckForUserStackOverflow(uintptr_t fault_va, bool skip_shadow_check)
{
    NTSTATUS shadow_status;

    if (thread_is_excluded_from_stack_handling())
        return STATUS_GUARD_PAGE_VIOLATION;

    // A recognized shadow-stack fault is handled here and returned,
    // bypassing ordinary stack handling.
    if (!skip_shadow_check && MiCheckShadowStackOverflow(fault_va, &shadow_status))
        return shadow_status;

    return MiGetTebStackControl(&stack_control, fault_va); // omitted
}

bool MiCheckShadowStackOverflow(uintptr_t fault_va, NTSTATUS *status)
{
    *status = STATUS_STACK_OVERFLOW;

    if (!(MiFlags & (1ull << 26)))
        return false;

    vad = MiObtainReferencedVadEx(fault_va, 2, &lookup_status);
    if (vad == NULL)
        return false;

    bool recognized_shadow_region =
        (MiReadVadFlags(vad) & 0x01080000) == 0x01080000;   // observed mask
    uintptr_t region_start = /* VAD starting VPN reconstructed as a VA */;

    MiUnlockAndDereferenceVadShared(vad);
    if (!recognized_shadow_region)
        return false;

    uintptr_t next_page = ALIGN_DOWN(fault_va, 0x1000) - 0x1000;

    if (next_page <= fault_va && next_page > region_start) {
        size_t size = 0x1000;
        if (ZwAllocateVirtualMemory(NtCurrentProcess(), &next_page, 0, &size,
                                    MEM_COMMIT, PAGE_READONLY | PAGE_GUARD) >= 0)
            *status = 0x113;   // observed success sentinel
    }

    return true;  // "recognized/handled"
}
```

To tie this back to the guard page shadow stack introspection approach -- this code shows that the kernel will end up clearing the guard page and moving on before we (in user-mode) would ever get the chance to handle the exception. If the address is recognized as being in a shadow-stack region, the kernel just handles it as any other stack fault -- including guard violations we induce by manually setting `PAGE_GUARD` on the shadow stack. Finally, let's look at the default page protections:

![Shadow stack pages viewed with System Informer](/shadow-stack-ro.png)

The shadow stack's initial page is *read-only*. So instrumenting it with VEH isn't a clean option. For a clean-room solution, a better approach is [HyperDbg](https://github.com/HyperDbg/HyperDbg). Since we can monitor all memory accesses at the hypervisor level, we can monitor shadow stack access without interfering with the OS.

--- 

Now -- we want to see how those lower addresses get populated within the shadow stack. This means monitoring the shadow stack from the very beginning of the page up to the `WaitForSingleObject` call. We can't just create a suspended thread, because Windows won't fill the shadow stack page until the thread first accesses it. Instead, we need to set up monitoring of the page through HyperDbg. We can also be clever and make that first read occur externally:

```c++
// Read the shadow stack pointer of a suspended thread from its CET xstate
bool read_shadow_stack_pointer(HANDLE thread, uint64_t& ssp_now) {
    DWORD len = 0;
    InitializeContext(nullptr, CONTEXT_ALL | CONTEXT_XSTATE, nullptr, &len);
    std::vector<unsigned char> storage(len + 63);
    auto* base = reinterpret_cast<unsigned char*>(
        (reinterpret_cast<uint64_t>(storage.data()) + 63) & ~static_cast<uint64_t>(63));
    PCONTEXT pctx = nullptr;
    DWORD used = len;
    ssp_now = 0;
    if (InitializeContext(base, CONTEXT_ALL | CONTEXT_XSTATE, &pctx, &used) &&
        GetThreadContext(thread, pctx)) {
        DWORD64 mask = 0;
        DWORD length = 0;
        XSAVE_CET_U_FORMAT* cet = nullptr;
        if (GetXStateFeaturesMask(pctx, &mask) && (mask & XSTATE_MASK_CET_U))
            cet = static_cast<XSAVE_CET_U_FORMAT*>(
                LocateXStateFeature(pctx, XSTATE_CET_U, &length));
        if (cet)
            ssp_now = cet->Ia32Pl3SspMsr;
    }
    return ssp_now != 0;
}

int main() {
    // <SNIP>

    // Spawn the thread suspended, cleaning up the event objects if 
    // that fails
    HANDLE thread = CreateThread(
        nullptr,
        0,
        (LPTHREAD_START_ROUTINE)observed_thread,
        nullptr,
        CREATE_SUSPENDED,
        nullptr
    );
    if (!thread) {
        CloseHandle(g_ev_ready);
        CloseHandle(g_ev_release);
        return GetLastError();
    }

    // Locate the suspended thread's shadow stack page. Reading from
    // the page triggers the system to create its memory backing
    uint64_t ssp_now = 0;
    read_shadow_stack_pointer(thread, ssp_now);
    uintptr_t page = static_cast<uintptr_t>(ssp_now - 0x1000);
    volatile uint64_t touched = *(volatile uint64_t*)(page + 0xFF8);
    (void)touched;

    // <SNIP>
}
```

My primary test run yielded an initial SSP value of `cd9faff000`. With that, HyperDbg made short work of the monitoring piece:

```
1: kHyperDbg> .process2 pid 209c
press 'g' to continue the debuggee, if the pid or the process object address is valid then the debuggee will be automatically paused when it attached to the target process

1: kHyperDbg> g
debuggee is running...
switched to the specified process
ntkrnlmp!SwapContext+0x3e0:
fffff802`f12b6920    0F 22 D9                            mov cr3, rcx

3: kHyperDbg> dq 611d8ff000-1000+ff8 l 1
00000061`1d8feff8  00000000`00000000 ????????

3: kHyperDbg> !monitor w 611d8ff000-1000 l 1000 script { printf("push addr=%llx rip=%llx rsp=%llx\n", $context, @rip, @rsp); }

3: kHyperDbg> g
debuggee is running...
```

In total, the run caught 186 pushes to the shadow stack. The picture becomes even clearer after resolving symbols:

```
shadow stack top: cd9faff000   pages recorded: 186 pushes

[  0] slot -0x8    ntoskrnl.exe!KePopulateContinuationContext+0x30
[  1] slot -0x10   ntdll.dll!LdrInitializeThunk+0x9           
[  2] slot -0x18   ntdll.dll!LdrpInitialize+0x27                          
[  3] slot -0x20   ntdll.dll!_cpu_features_init+0xb
<SNIP>
[182] slot -0x18   ShadowStackExamination.exe!observed_thread+0x12
[183] slot -0x18   ShadowStackExamination.exe!observed_thread+0x1e
[184] slot -0x20   KERNELBASE.dll!SetEvent+0x6
[185] slot -0x18   KERNELBASE.dll!WaitForSingleObjectEx+0xa8

stack writes: 

sp=fffffd894ea4ed78 (kernel)
sp=000000cd9f9ff250 (user)
sp=000000cd9f9ff220 (user)
sp=000000cd9f9ff1f0 (user)
<SNIP>
sp=000000cd9f9ff780 (user)
sp=000000cd9f9ff780 (user)
sp=000000cd9f9ff750 (user)
sp=000000cd9f9ff710 (user)
```

I highly recommend examining the [full listing](https://gist.github.com/joshfinley/55696cc85866ded55c0286c1a518a5b7), as it provides a good outline of the surprising number of operations involved in user thread startup. Note that this tracks *writers of the shadow stack*, not what is written at each slot. That's why the first entry shows a kernel address `ntoskrnl.exe!KePopulateContinuationContext+0x30`. Let's look at this function in more detail.

This address resolved as `1403ecae0`, `wrussq qword [rax], r8` on my testing VM (24H2 10.0.26100.9457), a direct quad-word write to the shadow stack and the only one in the trace from kernel mode. This means that the kernel's thread startup sequence explicitly writes the first continuation call. A loose outline of the startup procedure:

```
KxStartUserThread
  └─ PspUserThreadStartup          
      └─ PspInitializeThunkContext
          └─ KePopulateContinuationContext
```

`PspInitializeThunkContext` calls `KePopulateContinuationContext` with the `Rip` value from a `CONTEXT` structure setup previously. That value is what makes it into `r8` and therefore the SSP.

```asm
140954a07  mov     rcx, qword [r15+0xf8]            ; CONTEXT.Rip
140954a0e  call    KePopulateContinuationContext
<SNIP>
140420CE0  add     rdx, -8          ; initial SSP → first occupied slot
140420CE4  mov     rax, rdx
140420CE7  wrussq  qword [rdx], r8  ; write initial_rip into that slot
140420CED  shr     rdx, 32
140420CF1  wrmsr                    ; publish updated IA32_PL3_SSP
140420cf3  retn 
```

An EPT hook on that address at the time of write confirms the value of `r8`:

```
!epthook nt!KePopulateContinuationContext+0x30 script {
    printf("r8(value)=%llx  rax(slot)=%llx  rip=%llx rsp=%llx\n", @r8, @rax, @rip, @rsp);
}

r8(value)=7ff8c060cac0  rax(slot)=1d00ffeff8  rip=fffff802791ecae0 rsp=fffffd894dee6d78
<SNIP>
```

Thats `RtlUserThreadStart`!

```
3: kHyperDbg> u 7ff8c060cac0
ntdll!RtlUserThreadStart:
00007ff8`c060cac0    48 83 EC 48     sub rsp, 0x48
00007ff8`c060cac4    4C 8B C9        mov r9, rcx
```

---

That's enough tracing for this article. Notice how we started from a mere `rdsspq` and wound up in the kernel's thread startup sequence code. These routines are some of the most important in the entire system and we've only begun to scratch the surface. Next time, we'll shift from simply observing the shadow stack's structure to studying its actual behavior.