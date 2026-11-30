# KVMARM 邮件列表 AI 总结报告

**生成时间**: 2026-11-30 06:27:00

**分析周期**: 最近 7 天

## 📊 总体统计

- **总邮件数**: 570
- **总 Thread 数**: 73
- **大型 Thread** (>20封): 11 个

### 分类分布

- **PATCH**: 53 threads (435 邮件)
- **RFC**: 20 threads (135 邮件)

---

## 📌 PATCH

共 53 个 thread

---

### Thread 1: [PATCH v4 00/11] KVM: arm64: CCA: Prepare Realm memory management

**📧 邮件数**: 39 | **👥 参与者**: 5 | **📅 开始时间**: Mon, 23 Nov 2026 10:42:20 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:39, 30934 tokens)

#### 📝 邮件列表

1. **[11-23 10:42]** [PATCH v4 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
2. **[11-23 10:42]** [PATCH v4 01/11] KVM: arm64: guest_memfd: Check mmap support when preparing memslot
   - 发件人: Steven Price <steven.price@arm.com>
3. **[11-23 10:42]** [PATCH v4 02/11] KVM: arm64: CCA: Introduce Realms
   - 发件人: Steven Price <steven.price@arm.com>
4. **[11-23 10:42]** [PATCH v4 03/11] KVM: arm64: Pass range filter to stage2_unmap_range
   - 发件人: Steven Price <steven.price@arm.com>
5. **[11-23 10:42]** [PATCH v4 04/11] KVM: arm64: Dispatch stage-2 destruction by VM flavor
   - 发件人: Steven Price <steven.price@arm.com>
6. **[11-23 10:42]** [PATCH v4 05/11] KVM: arm64: CCA: Add basic infrastructure for creating a realm
   - 发件人: Steven Price <steven.price@arm.com>
7. **[11-23 10:42]** [PATCH v4 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
8. **[11-23 10:42]** [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
9. **[11-23 10:42]** [PATCH v4 08/11] KVM: Allow architectures to reject memslot changes before invalidation
   - 发件人: Steven Price <steven.price@arm.com>
10. **[11-23 10:42]** [PATCH v4 09/11] KVM: arm64: CCA: Prevent memslot modifications after Realm creation
   - 发件人: Steven Price <steven.price@arm.com>
11. **[11-23 10:42]** [PATCH v4 10/11] KVM: arm64: CCA: Support runtime faulting of memory
   - 发件人: Steven Price <steven.price@arm.com>
12. **[11-23 10:42]** [PATCH v4 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU operations
   - 发件人: Steven Price <steven.price@arm.com>
13. **[11-23 11:00]** Re: [PATCH v4 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: sashiko-bot@kernel.org
14. **[11-23 11:04]** Re: [PATCH v4 01/11] KVM: arm64: guest_memfd: Check mmap support
 when preparing memslot
   - 发件人: sashiko-bot@kernel.org
15. **[11-23 11:12]** Re: [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: sashiko-bot@kernel.org
16. **[11-23 11:14]** Re: [PATCH v4 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: sashiko-bot@kernel.org
17. **[11-23 11:23]** Re: [PATCH v4 04/11] KVM: arm64: Dispatch stage-2 destruction by VM
 flavor
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
18. **[11-23 11:35]** Re: [PATCH v4 05/11] KVM: arm64: CCA: Add basic infrastructure for
 creating a realm
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
19. **[11-23 11:57]** Re: [PATCH v4 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
20. **[11-23 13:32]** Re: [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
21. **[11-23 22:39]** Re: [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
22. **[11-24 00:01]** Re: [PATCH v4 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
23. **[11-24 00:20]** Re: [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
24. **[11-24 18:47]** Re: [PATCH v4 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
25. **[11-24 15:30]** Re: [PATCH v4 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Ackerley Tng <ackerleytng@google.com>
26. **[11-24 16:09]** Re: [PATCH v4 09/11] KVM: arm64: CCA: Prevent memslot modifications
 after Realm creation
   - 发件人: Ackerley Tng <ackerleytng@google.com>
27. **[11-25 09:51]** Re: [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
28. **[11-25 11:31]** Re: [PATCH v4 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Steven Price <steven.price@arm.com>
29. **[11-25 11:32]** Re: [PATCH v4 04/11] KVM: arm64: Dispatch stage-2 destruction by VM
 flavor
   - 发件人: Steven Price <steven.price@arm.com>
30. **[11-25 11:51]** Re: [PATCH v4 05/11] KVM: arm64: CCA: Add basic infrastructure for
 creating a realm
   - 发件人: Steven Price <steven.price@arm.com>
31. **[11-25 11:54]** Re: [PATCH v4 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
32. **[11-25 14:58]** Re: [PATCH v4 09/11] KVM: arm64: CCA: Prevent memslot modifications
 after Realm creation
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
33. **[11-25 15:36]** Re: [PATCH v4 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
34. **[11-25 16:42]** Re: [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
35. **[11-25 16:46]** Re: [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
36. **[11-25 16:47]** Re: [PATCH v4 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
37. **[11-26 09:44]** Re: [PATCH v4 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
38. **[11-26 16:47]** Re: [PATCH v4 09/11] KVM: arm64: CCA: Prevent memslot modifications
 after Realm creation
   - 发件人: Steven Price <steven.price@arm.com>
39. **[11-26 17:02]** Re: [PATCH v4 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Steven Price <steven.price@arm.com>

---

### Thread 2: [PATCH 0/3] KVM: arm64: Fix pre-first-run KVM_PRE_FAULT_MEMORY vcpu_load() issues

**📧 邮件数**: 34 | **👥 参与者**: 9 | **📅 开始时间**: Mon, 23 Nov 2026 15:09:14 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:34, 18641 tokens)

#### 📝 邮件列表

1. **[11-23 15:09]** [PATCH 0/3] KVM: arm64: Fix pre-first-run KVM_PRE_FAULT_MEMORY vcpu_load() issues
   - 发件人: Jia He <justin.he@arm.com>
2. **[11-23 15:09]** [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Jia He <justin.he@arm.com>
3. **[11-23 15:09]** [PATCH 2/3] KVM: arm64: nv: Don't request or attempt L1 VNCR mapping without vncr_tlb
   - 发件人: Jia He <justin.he@arm.com>
4. **[11-23 15:09]** [PATCH 3/3] KVM: selftests: arm64: Test KVM_PRE_FAULT_MEMORY before first KVM_RUN
   - 发件人: Jia He <justin.he@arm.com>
5. **[11-23 17:20]** Re: [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[11-23 17:36]** Re: [PATCH 2/3] KVM: arm64: nv: Don't request or attempt L1 VNCR mapping without vncr_tlb
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[11-23 17:50]** Re: [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
8. **[11-23 19:24]** [PATCH 0/3] KVM: arm64: Convert GIC idreg sanitisation to the confic framework
   - 发件人: Marc Zyngier <maz@kernel.org>
9. **[11-23 19:24]** [PATCH 1/3] KVM: arm64: Add enum support to idreg sanitisation
   - 发件人: Marc Zyngier <maz@kernel.org>
10. **[11-23 19:24]** [PATCH 2/3] KVM: arm64: Add GIC idregs sanitisation to common framework
   - 发件人: Marc Zyngier <maz@kernel.org>
11. **[11-23 19:24]** [PATCH 3/3] KVM: arm64: Drop open-coded GIC idreg sanitisation
   - 发件人: Marc Zyngier <maz@kernel.org>
12. **[11-23 19:34]** Re: [PATCH 1/3] KVM: arm64: Add enum support to idreg sanitisation
   - 发件人: sashiko-bot@kernel.org
13. **[11-24 01:39]** RE: [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Justin He <Justin.He@arm.com>
14. **[11-24 01:42]** RE: [PATCH 2/3] KVM: arm64: nv: Don't request or attempt L1 VNCR
 mapping without vncr_tlb
   - 发件人: Justin He <Justin.He@arm.com>
15. **[11-24 15:11]** Re: [PATCH 3/3] KVM: selftests: arm64: Test KVM_PRE_FAULT_MEMORY
 before first KVM_RUN
   - 发件人: Yao Yuan <yaoyuan@linux.alibaba.com>
16. **[11-24 08:12]** RE: [PATCH 3/3] KVM: selftests: arm64: Test KVM_PRE_FAULT_MEMORY
 before first KVM_RUN
   - 发件人: Justin He <Justin.He@arm.com>
17. **[11-24 08:35]** Re: [PATCH 1/3] KVM: arm64: Add enum support to idreg sanitisation
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
18. **[11-24 09:05]** Re: [PATCH 2/3] KVM: arm64: Add GIC idregs sanitisation to common framework
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
19. **[11-24 09:06]** RE: [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Justin He <Justin.He@arm.com>
20. **[11-24 09:38]** Re: [PATCH 3/3] KVM: arm64: Drop open-coded GIC idreg sanitisation
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
21. **[11-24 09:44]** Re: [PATCH 0/3] KVM: arm64: Convert GIC idreg sanitisation to the
 confic framework
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
22. **[11-24 10:50]** Re: [PATCH 3/3] KVM: arm64: Drop open-coded GIC idreg sanitisation
   - 发件人: Marc Zyngier <maz@kernel.org>
23. **[11-24 12:02]** Re: [PATCH 3/3] KVM: arm64: Drop open-coded GIC idreg sanitisation
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
24. **[11-24 12:50]** Re: [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Marc Zyngier <maz@kernel.org>
25. **[11-24 13:18]** RE: [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Justin He <Justin.He@arm.com>
26. **[11-24 13:28]** Re: [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Marc Zyngier <maz@kernel.org>
27. **[11-24 16:53]** Re: [PATCH 1/3] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
28. **[11-25 15:50]** Re: [PATCH 1/3] KVM: arm64: Add enum support to idreg sanitisation
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
29. **[11-27 18:31]** [PATCH 0/3] KVM: arm64: nv: Fix AT emulation for nested
 virtualization
   - 发件人: Dan Carpenter <dan@pereq.eu>
30. **[11-27 18:31]** [PATCH 1/3] KVM: arm64: nv: Fix AT emulation for TCR2_EL1
   - 发件人: Dan Carpenter <dan@pereq.eu>
31. **[11-27 18:31]** [PATCH 2/3] KVM: arm64: Load no-access permissions when S1PIE or
 S1POE is hidden
   - 发件人: Dan Carpenter <dan@pereq.eu>
32. **[11-27 18:31]** [PATCH 3/3] KVM: arm64: nv: Update the shadow MMU's VMID for AT
 emulation
   - 发件人: Dan Carpenter <dan@pereq.eu>
33. **[11-27 16:01]** Re: [PATCH 1/3] KVM: arm64: nv: Fix AT emulation for TCR2_EL1
   - 发件人: sashiko-bot@kernel.org
34. **[11-28 12:28]** Re: [PATCH 1/3] KVM: arm64: nv: Fix AT emulation for TCR2_EL1
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 3: [PATCH v4 00/25] KVM: s390: arm64: System Registers

**📧 邮件数**: 30 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 27 Nov 2026 15:22:03 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:30, 52469 tokens)

#### 📝 邮件列表

1. **[11-27 15:22]** [PATCH v4 00/25] KVM: s390: arm64: System Registers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
2. **[11-27 15:22]** [PATCH v4 01/25] KVM: arm64: Route VM ID register accesses through
 helpers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
3. **[11-27 15:22]** [PATCH v4 02/25] KVM: arm64: Refactor idreg caching into dedicated
 structure
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
4. **[11-27 15:22]** [PATCH v4 03/25] KVM: arm64: Extract number of sys_reg_desc into a
 constant
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
5. **[11-27 15:22]** [PATCH v4 04/25] arm64: sysreg: Convert OSLSR to automatic
 register generation
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
6. **[11-27 15:22]** [PATCH v4 05/25] arm64: vdso: Define ARM64_S390_COMMON=1 for all
 vdso builds
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
7. **[11-27 15:22]** [PATCH v4 06/25] arm64: Prepare headers for sysreg sharing with
 s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
8. **[11-27 15:22]** [PATCH v4 07/25] arm64: Share system register related headers and
 functions with s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
9. **[11-27 15:22]** [PATCH v4 08/25] KVM: s390: arm64: Prepare for sharing arm64 SVE
 and ftr-reg code
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
10. **[11-27 15:22]** [PATCH v4 09/25] KVM: arm64: Prepare sys_regs.c for sharing with
 s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
11. **[11-27 15:22]** [PATCH v4 10/25] KVM: arm64: Share system register code with s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
12. **[11-27 15:22]** [PATCH v4 11/25] s390: tools: Share arm64/kvm headers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
13. **[11-27 15:22]** [PATCH v4 12/25] s390: Add range check asm macro
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
14. **[11-27 15:22]** [PATCH v4 13/25] s390: Read/write ARM system registers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
15. **[11-27 15:22]** [PATCH v4 14/25] s390: Query arm guest time
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
16. **[11-27 15:22]** [PATCH v4 15/25] KVM: s390: arm64: Query Available Arm features
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
17. **[11-27 15:22]** [PATCH v4 16/25] KVM: s390: arm64: Verify machine feature set
 before loading
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
18. **[11-27 15:22]** [PATCH v4 17/25] KVM: s390: arm64: Implement feature sanitisation
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
19. **[11-27 15:22]** [PATCH v4 18/25] KVM: s390: arm64: Implement arm system register
 managing infrastructure
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
20. **[11-27 15:22]** [PATCH v4 19/25] KVM: s390: arm64: Integrate system registers into
 the host
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
21. **[11-27 15:22]** [PATCH v4 20/25] KVM: s390: arm64: Use QAAF init save area
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
22. **[11-27 15:22]** [PATCH v4 21/25] KVM: s390: arm64: Implement exception injection
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
23. **[11-27 15:22]** [PATCH v4 22/25] KVM: s390: arm64: Finalize page fault handling
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
24. **[11-27 15:22]** [PATCH v4 23/25] KVM: s390: arm64: Implement SVE for arm guests
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
25. **[11-27 15:22]** [PATCH v4 24/25] KVM: s390: arm64: Promote PTRAUTH capability
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
26. **[11-27 15:22]** [PATCH v4 25/25] s390: Report AEF features to sysfs
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
27. **[11-27 14:36]** Re: [PATCH v4 10/25] KVM: arm64: Share system register code with
 s390
   - 发件人: sashiko-bot@kernel.org
28. **[11-27 14:44]** Re: [PATCH v4 17/25] KVM: s390: arm64: Implement feature
 sanitisation
   - 发件人: sashiko-bot@kernel.org
29. **[11-27 14:48]** Re: [PATCH v4 21/25] KVM: s390: arm64: Implement exception
 injection
   - 发件人: sashiko-bot@kernel.org
30. **[11-27 15:04]** Re: [PATCH v4 18/25] KVM: s390: arm64: Implement arm system
 register managing infrastructure
   - 发件人: sashiko-bot@kernel.org

---

### Thread 4: [PATCH v4 00/19] kho, liveupdate: Add feature header for fine-grained
 ABI compatibility

**📧 邮件数**: 28 | **👥 参与者**: 5 | **📅 开始时间**: Tue, 10 Nov 2026 05:01:43 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:12 新:16, 8128 tokens)

#### 📝 邮件列表

1. **[11-10 05:01]** [PATCH v4 00/19] kho, liveupdate: Add feature header for fine-grained
 ABI compatibility
   - 发件人: Tarun Sahu <tarunsahu@google.com>
2. **[11-10 05:01]** [PATCH v4 02/19] kho: block: Record the entry size in the block header
   - 发件人: Tarun Sahu <tarunsahu@google.com>
3. **[11-10 05:01]** [PATCH v4 03/19] kho, memfd_luo: Reference struct kho_vmalloc via
 serialized pointer
   - 发件人: Tarun Sahu <tarunsahu@google.com>
4. **[11-10 05:01]** [PATCH v4 04/19] liveupdate: Reference struct luo_file_set_ser via
 serialized pointer
   - 发件人: Tarun Sahu <tarunsahu@google.com>
5. **[11-10 05:01]** [PATCH v4 05/19] kho: Add feature header for fine-grained ABI compatibility
   - 发件人: Tarun Sahu <tarunsahu@google.com>
6. **[11-10 05:01]** [PATCH v4 07/19] kho: vmalloc: Add the feature header
   - 发件人: Tarun Sahu <tarunsahu@google.com>
7. **[11-10 05:01]** [PATCH v4 08/19] kho: block: Add the feature header to blocks
   - 发件人: Tarun Sahu <tarunsahu@google.com>
8. **[11-10 05:02]** [PATCH v4 18/19] mm: memfd_luo: Add feature header to struct memfd_luo_folio_ser
   - 发件人: Tarun Sahu <tarunsahu@google.com>
9. **[11-10 17:07]** Re: [PATCH v4 08/19] kho: block: Add the feature header to blocks
   - 发件人: David Matlack <dmatlack@google.com>
10. **[11-14 09:34]** Re: [PATCH v4 08/19] kho: block: Add the feature header to blocks
   - 发件人: tarunsahu@google.com
11. **[11-15 19:39]** Re: [PATCH v4 02/19] kho: block: Record the entry size in the block
 header
   - 发件人: Mike Rapoport <rppt@kernel.org>
12. **[11-20 18:19]** Re: [PATCH v4 03/19] kho, memfd_luo: Reference struct kho_vmalloc
 via serialized pointer
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
13. **[11-23 13:52]** Re: [PATCH v4 04/19] liveupdate: Reference struct luo_file_set_ser
 via serialized pointer
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
14. **[11-23 14:56]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
15. **[11-23 09:32]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: David Matlack <dmatlack@google.com>
16. **[11-24 15:25]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
17. **[11-24 11:02]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: David Matlack <dmatlack@google.com>
18. **[11-24 16:39]** Re: [PATCH v4 03/19] kho, memfd_luo: Reference struct kho_vmalloc
 via serialized pointer
   - 发件人: David Matlack <dmatlack@google.com>
19. **[11-25 14:43]** Re: [PATCH v4 03/19] kho, memfd_luo: Reference struct kho_vmalloc
 via serialized pointer
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
20. **[11-25 09:40]** Re: [PATCH v4 03/19] kho, memfd_luo: Reference struct kho_vmalloc
 via serialized pointer
   - 发件人: David Matlack <dmatlack@google.com>
21. **[11-26 12:17]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
22. **[11-26 16:35]** Re: [PATCH v4 03/19] kho, memfd_luo: Reference struct kho_vmalloc
 via serialized pointer
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
23. **[11-26 17:22]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
24. **[11-26 18:03]** Re: [PATCH v4 07/19] kho: vmalloc: Add the feature header
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
25. **[11-26 18:04]** Re: [PATCH v4 08/19] kho: block: Add the feature header to blocks
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
26. **[11-26 18:49]** Re: [PATCH v4 18/19] mm: memfd_luo: Add feature header to struct
 memfd_luo_folio_ser
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
27. **[11-28 13:00]** Re: [PATCH v4 02/19] kho: block: Record the entry size in the block header
   - 发件人: tarunsahu@google.com
28. **[11-28 14:29]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI compatibility
   - 发件人: tarunsahu@google.com

---

### Thread 5: [PATCH kvmtool v6 00/23] arm64: Support GICv5-based guests

**📧 邮件数**: 27 | **👥 参与者**: 3 | **📅 开始时间**: Wed, 25 Nov 2026 15:13:33 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:27, 17220 tokens)

#### 📝 邮件列表

1. **[11-25 15:13]** [PATCH kvmtool v6 00/23] arm64: Support GICv5-based guests
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
2. **[11-25 15:13]** [PATCH kvmtool v6 01/23] arm64: Propagate IRQ routing initialisation errors
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
3. **[11-25 15:13]** [PATCH kvmtool v6 02/23] arm64: Close the ITS descriptor when setup fails
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
4. **[11-25 15:13]** [PATCH kvmtool v6 03/23] arm64: Split GIC device setup
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
5. **[11-25 15:13]** [PATCH kvmtool v6 04/23] Sync kernel UAPI headers with v7.4-rc1
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
6. **[11-25 15:13]** [PATCH kvmtool v6 05/23] arm64: Add GICv5 irqchip device support
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
7. **[11-25 15:13]** [PATCH kvmtool v6 06/23] arm64: Configure GIC interrupt bases
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
8. **[11-25 15:13]** [PATCH kvmtool v6 07/23] irq: Allow the initial interrupt line number to be set
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
9. **[11-25 15:13]** [PATCH kvmtool v6 08/23] arm64: Start GICv5 SPI line allocation at zero
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
10. **[11-25 15:13]** [PATCH kvmtool v6 09/23] arm64: Configure the GICv5 IRS
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
11. **[11-25 15:13]** [PATCH kvmtool v6 10/23] arm64: Define GICv5 interrupt types
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
12. **[11-25 15:13]** [PATCH kvmtool v6 11/23] arm64: Describe the PMU interrupt for GICv5
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
13. **[11-25 15:13]** [PATCH kvmtool v6 12/23] arm64: Describe timer PPIs for GICv5
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
14. **[11-25 15:13]** [PATCH kvmtool v6 13/23] arm64: Assign CPU DT phandles
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
15. **[11-25 15:13]** [PATCH kvmtool v6 14/23] arm64: Describe the GICv5 CPU interface in the DT
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
16. **[11-25 15:13]** [PATCH kvmtool v6 15/23] arm64: Describe the GICv5 IRS in the DT
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
17. **[11-25 15:13]** [PATCH kvmtool v6 16/23] arm64: Generate GICv5 SPI specifiers for platform devices
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
18. **[11-25 15:13]** [PATCH kvmtool v6 17/23] arm64: Generate GICv5 PCI INTx specifiers
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
19. **[11-25 15:13]** [PATCH kvmtool v6 18/23] arm64: Expose the GICv5 irqchip option
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
20. **[11-25 15:13]** [PATCH kvmtool v6 19/23] arm64: Add proposed GICv5 ITS UAPI definitions
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
21. **[11-25 15:13]** [PATCH kvmtool v6 20/23] arm64: Add GICv5 ITS device support
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
22. **[11-25 15:13]** [PATCH kvmtool v6 21/23] arm64: Describe the GICv5 ITS in the DT
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
23. **[11-25 15:13]** [PATCH kvmtool v6 22/23] arm64: Map PCI MSI requester IDs to the GICv5 ITS
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
24. **[11-25 15:13]** [PATCH kvmtool v6 23/23] arm64: Expose the GICv5 ITS irqchip option
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
25. **[11-26 10:22]** Re: [PATCH kvmtool v6 00/23] arm64: Support GICv5-based guests
   - 发件人: Vladimir Murzin <vladimir.murzin@arm.com>
26. **[11-26 17:16]** Re: [PATCH kvmtool v6 00/23] arm64: Support GICv5-based guests
   - 发件人: Will Deacon <will@kernel.org>
27. **[11-27 17:03]** Re: [PATCH kvmtool v6 00/23] arm64: Support GICv5-based guests
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>

---

### Thread 6: [PATCH kvmtool v7 00/23] arm64: Support GICv5-based guests

**📧 邮件数**: 25 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 27 Nov 2026 17:01:22 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:25, 17591 tokens)

#### 📝 邮件列表

1. **[11-27 17:01]** [PATCH kvmtool v7 00/23] arm64: Support GICv5-based guests
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
2. **[11-27 17:01]** [PATCH kvmtool v7 01/23] arm64: Propagate IRQ routing initialisation errors
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
3. **[11-27 17:01]** [PATCH kvmtool v7 02/23] arm64: Close the ITS descriptor when setup fails
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
4. **[11-27 17:01]** [PATCH kvmtool v7 03/23] arm64: Split GIC device setup
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
5. **[11-27 17:01]** [PATCH kvmtool v7 04/23] Sync kernel UAPI headers with v7.4-rc1
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
6. **[11-27 17:01]** [PATCH kvmtool v7 05/23] arm64: Add GICv5 irqchip device support
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
7. **[11-27 17:01]** [PATCH kvmtool v7 06/23] arm64: Configure GIC interrupt bases
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
8. **[11-27 17:01]** [PATCH kvmtool v7 07/23] irq: Allow the initial interrupt line number to be set
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
9. **[11-27 17:01]** [PATCH kvmtool v7 08/23] arm64: Start GICv5 SPI line allocation at zero
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
10. **[11-27 17:01]** [PATCH kvmtool v7 09/23] arm64: Configure the GICv5 IRS
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
11. **[11-27 17:01]** [PATCH kvmtool v7 10/23] arm64: Define GICv5 interrupt types
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
12. **[11-27 17:01]** [PATCH kvmtool v7 11/23] arm64: Describe the PMU interrupt for GICv5
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
13. **[11-27 17:01]** [PATCH kvmtool v7 12/23] arm64: Describe timer PPIs for GICv5
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
14. **[11-27 17:01]** [PATCH kvmtool v7 13/23] arm64: Assign CPU DT phandles
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
15. **[11-27 17:01]** [PATCH kvmtool v7 14/23] arm64: Describe the GICv5 CPU interface in the DT
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
16. **[11-27 17:01]** [PATCH kvmtool v7 15/23] arm64: Describe the GICv5 IRS in the DT
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
17. **[11-27 17:01]** [PATCH kvmtool v7 16/23] arm64: Generate GICv5 SPI specifiers for platform devices
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
18. **[11-27 17:01]** [PATCH kvmtool v7 17/23] arm64: Generate GICv5 PCI INTx specifiers
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
19. **[11-27 17:01]** [PATCH kvmtool v7 18/23] arm64: Expose the GICv5 irqchip option
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
20. **[11-27 17:01]** [PATCH kvmtool v7 19/23] arm64: Add proposed GICv5 ITS UAPI definitions
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
21. **[11-27 17:01]** [PATCH kvmtool v7 20/23] arm64: Add GICv5 ITS device support
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
22. **[11-27 17:01]** [PATCH kvmtool v7 21/23] arm64: Describe the GICv5 ITS in the DT
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
23. **[11-27 17:01]** [PATCH kvmtool v7 22/23] arm64: Map PCI MSI requester IDs to the GICv5 ITS
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
24. **[11-27 17:01]** [PATCH kvmtool v7 23/23] arm64: Expose the GICv5 ITS irqchip option
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
25. **[11-27 18:39]** Re: [PATCH kvmtool v7 00/23] arm64: Support GICv5-based guests
   - 发件人: Will Deacon <will@kernel.org>

---

### Thread 7: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts

**📧 邮件数**: 25 | **👥 参与者**: 6 | **📅 开始时间**: Tue, 24 Nov 2026 07:28:42 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:25, 9373 tokens)

#### 📝 邮件列表

1. **[11-24 07:28]** [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Usama Arif <usama.arif@linux.dev>
2. **[11-25 17:14]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Leonardo Bras <leo.bras@arm.com>
3. **[11-25 17:55]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Usama Arif <usama.arif@linux.dev>
4. **[11-25 18:25]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Leonardo Bras <leo.bras@arm.com>
5. **[11-25 21:42]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Usama Arif <usama.arif@linux.dev>
6. **[11-25 21:53]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB
 hosts
   - 发件人: sashiko-bot@kernel.org
7. **[11-26 08:06]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
8. **[11-26 12:56]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Marc Zyngier <maz@kernel.org>
9. **[11-26 14:32]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Usama Arif <usama.arif@linux.dev>
10. **[11-26 15:19]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Leonardo Bras <leo.bras@arm.com>
11. **[11-26 15:34]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
12. **[11-26 15:55]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Leonardo Bras <leo.bras@arm.com>
13. **[11-26 15:58]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Marc Zyngier <maz@kernel.org>
14. **[11-26 16:30]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
15. **[11-26 16:45]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
16. **[11-26 16:52]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
17. **[11-26 16:53]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
18. **[11-26 17:07]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Leonardo Bras <leo.bras@arm.com>
19. **[11-26 17:18]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
20. **[11-26 17:44]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Leonardo Bras <leo.bras@arm.com>
21. **[11-26 18:25]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Leonardo Bras <leo.bras@arm.com>
22. **[11-27 13:29]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
23. **[11-27 14:28]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Usama Arif <usama.arif@linux.dev>
24. **[11-27 14:38]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Usama Arif <usama.arif@linux.dev>
25. **[11-27 14:45]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB
 hosts
   - 发件人: sashiko-bot@kernel.org

---

### Thread 8: [PATCH v2 00/20] KVM: arm64: Support debug, SVE, MOPS, PIE/POE, FPMR and more in protected VMs

**📧 邮件数**: 25 | **👥 参与者**: 2 | **📅 开始时间**: Wed, 25 Nov 2026 15:38:51 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:25, 19207 tokens)

#### 📝 邮件列表

1. **[11-25 15:38]** [PATCH v2 00/20] KVM: arm64: Support debug, SVE, MOPS, PIE/POE, FPMR and more in protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[11-25 15:38]** [PATCH v2 01/20] KVM: arm64: Only allow ptrauth for a pVM on a system with full ptrauth
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
3. **[11-25 15:38]** [PATCH v2 02/20] KVM: arm64: Don't advertise the host's MTE_frac to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
4. **[11-25 15:38]** [PATCH v2 03/20] KVM: arm64: Add support for self-hosted debug in protected guests
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
5. **[11-25 15:38]** [PATCH v2 04/20] KVM: arm64: Remove redundant kern_hyp_va() calls from the pKVM FP sync
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
6. **[11-25 15:38]** [PATCH v2 05/20] KVM: arm64: Allocate a protected vCPU's SVE state at EL2
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
7. **[11-25 15:38]** [PATCH v2 06/20] KVM: arm64: Advertise ID_AA64ZFR0_EL1 to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
8. **[11-25 15:38]** [PATCH v2 07/20] KVM: arm64: Allow protected VMs to use SVE
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
9. **[11-25 15:38]** [PATCH v2 08/20] KVM: arm64: Move the VM's FGU initialisation into config.c
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
10. **[11-25 15:39]** [PATCH v2 09/20] KVM: arm64: Report an incomplete feature map with WARN_ON()
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
11. **[11-25 15:39]** [PATCH v2 10/20] KVM: arm64: Advertise the GICv3 CPU interface to protected VMs on GICv5
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
12. **[11-25 15:39]** [PATCH v2 11/20] KVM: arm64: Compute a protected vCPU's fine-grained traps at EL2
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
13. **[11-25 15:39]** [PATCH v2 12/20] KVM: arm64: Advertise TCR2, SCTLR2, S1PIE and S1POE to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
14. **[11-25 15:39]** [PATCH v2 13/20] KVM: arm64: Advertise MOPS to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
15. **[11-25 15:39]** [PATCH v2 14/20] KVM: arm64: Advertise FPMR to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
16. **[11-25 15:39]** [PATCH v2 15/20] KVM: arm64: Advertise HBC, CLRBHB, RPRFM, CSSC and LUT to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
17. **[11-25 15:39]** [PATCH v2 16/20] KVM: arm64: Advertise FAMINMAX, LSFE, LSUI and FPRCVT to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
18. **[11-25 15:39]** [PATCH v2 17/20] KVM: arm64: Advertise AFP and RPRES to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
19. **[11-25 15:39]** [PATCH v2 18/20] KVM: arm64: Advertise ECBHB, TIDCP1, TTST and LVA to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
20. **[11-25 15:39]** [PATCH v2 19/20] KVM: arm64: Advertise FP8 and F16MM to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
21. **[11-25 15:39]** [PATCH v2 20/20] KVM: arm64: Advertise ECV, HAFT and ETS3 to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
22. **[11-25 15:49]** Re: [PATCH v2 02/20] KVM: arm64: Don't advertise the host's
 MTE_frac to protected VMs
   - 发件人: sashiko-bot@kernel.org
23. **[11-25 15:52]** Re: [PATCH v2 02/20] KVM: arm64: Don't advertise the host's MTE_frac
 to protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
24. **[11-25 15:55]** Re: [PATCH v2 09/20] KVM: arm64: Report an incomplete feature map
 with WARN_ON()
   - 发件人: sashiko-bot@kernel.org
25. **[11-25 15:58]** Re: [PATCH v2 09/20] KVM: arm64: Report an incomplete feature map
 with WARN_ON()
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 9: [PATCH v2 0/8] KVM: arm64: Fix kvm_reset_vcpu() and SError
 handling for nested virt

**📧 邮件数**: 22 | **👥 参与者**: 5 | **📅 开始时间**: Wed, 25 Nov 2026 09:56:15 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:22, 9204 tokens)

#### 📝 邮件列表

1. **[11-25 09:56]** [PATCH v2 0/8] KVM: arm64: Fix kvm_reset_vcpu() and SError
 handling for nested virt
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[11-25 09:56]** [PATCH v2 1/8] KVM: arm64: Drop an incomplete MMIO access when
 resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[11-25 09:56]** [PATCH v2 2/8] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1 when
 resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[11-25 09:56]** [PATCH v2 3/8] KVM: arm64: Discard a pending SError when resetting
 a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
5. **[11-25 09:56]** [PATCH v2 4/8] KVM: arm64: nv: Discard nested SError in
 kvm_reset_vcpu()
   - 发件人: Dan Carpenter <dan@pereq.eu>
6. **[11-25 09:56]** [PATCH v2 5/8] KVM: arm64: nv: Replace a pending SError when
 injecting a new one
   - 发件人: Dan Carpenter <dan@pereq.eu>
7. **[11-25 09:56]** [PATCH v2 6/8] KVM: arm64: nv: Don't deliver a pending SError to
 the wrong guest
   - 发件人: Dan Carpenter <dan@pereq.eu>
8. **[11-25 09:56]** [PATCH v2 7/8] KVM: arm64: nv: Re-inject a stored SError after the
 exit is handled
   - 发件人: Dan Carpenter <dan@pereq.eu>
9. **[11-25 09:56]** [PATCH v2 8/8] KVM: arm64: selftests: Test that a vcpu reset
 clears the vcpu's state
   - 发件人: Dan Carpenter <dan@pereq.eu>
10. **[11-25 07:15]** Re: [PATCH v2 2/8] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1
 when resetting a vcpu
   - 发件人: sashiko-bot@kernel.org
11. **[11-25 07:24]** Re: [PATCH v2 6/8] KVM: arm64: nv: Don't deliver a pending SError
 to the wrong guest
   - 发件人: sashiko-bot@kernel.org
12. **[11-25 00:00]** Re: [PATCH v2 5/8] KVM: arm64: nv: Replace a pending SError when
 injecting a new one
   - 发件人: Oliver Upton <oupton@kernel.org>
13. **[11-25 00:04]** Re: [PATCH v2 6/8] KVM: arm64: nv: Don't deliver a pending SError to
 the wrong guest
   - 发件人: Oliver Upton <oupton@kernel.org>
14. **[11-25 09:08]** Re: [PATCH v2 2/8] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1
 when resetting a vcpu
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
15. **[11-25 12:14]** Re: [PATCH v2 2/8] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1
 when resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
16. **[11-25 12:18]** Re: [PATCH v2 2/8] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1
 when resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
17. **[11-25 12:32]** Re: [PATCH v2 2/8] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1
 when resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
18. **[11-25 12:51]** Re: [PATCH v2 5/8] KVM: arm64: nv: Replace a pending SError when
 injecting a new one
   - 发件人: Dan Carpenter <dan@pereq.eu>
19. **[11-25 14:05]** Re: [PATCH v2 6/8] KVM: arm64: nv: Don't deliver a pending SError to
 the wrong guest
   - 发件人: Dan Carpenter <dan@pereq.eu>
20. **[11-25 14:11]** Re: [PATCH v2 6/8] KVM: arm64: nv: Don't deliver a pending SError to
 the wrong guest
   - 发件人: Dan Carpenter <dan@pereq.eu>
21. **[11-26 14:37]** Re: [PATCH v2 2/8] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1
 when resetting a vcpu
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
22. **[11-26 17:04]** Re: [PATCH v2 2/8] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1
 when resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 10: [PATCH v4 00/23] Huge mapping support for protected VMs

**📧 邮件数**: 18 | **👥 参与者**: 2 | **📅 开始时间**: Tue, 17 Nov 2026 17:43:39 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:7 新:11, 2508 tokens)

#### 📝 邮件列表

1. **[11-17 17:43]** [PATCH v4 00/23] Huge mapping support for protected VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
2. **[11-17 17:43]** [PATCH v4 01/23] KVM: arm64: Prefault host stage-2 entries on block split
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
3. **[11-17 17:43]** [PATCH v4 08/23] KVM: arm64: Add a range to __pkvm_host_donate_guest()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
4. **[11-17 17:43]** [PATCH v4 11/23] KVM: arm64: Add a range to __pkvm_guest_share_host()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
5. **[11-17 17:43]** [PATCH v4 15/23] KVM: arm64: Add a range to pKVM ownership selftest
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
6. **[11-17 17:43]** [PATCH v4 19/23] KVM: arm64: Add __pkvm_host_split_guest HVC
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
7. **[11-17 17:44]** [PATCH v4 21/23] KVM: arm64: Add PKVM_HYP_REQ_SPLIT
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
8. **[11-23 19:24]** Re: [PATCH v4 01/23] KVM: arm64: Prefault host stage-2 entries on
 block split
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
9. **[11-23 19:30]** Re: [PATCH v4 08/23] KVM: arm64: Add a range to __pkvm_host_donate_guest()
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
10. **[11-23 19:47]** Re: [PATCH v4 11/23] KVM: arm64: Add a range to __pkvm_guest_share_host()
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
11. **[11-23 19:56]** Re: [PATCH v4 15/23] KVM: arm64: Add a range to pKVM ownership selftest
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
12. **[11-23 20:18]** Re: [PATCH v4 19/23] KVM: arm64: Add __pkvm_host_split_guest HVC
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
13. **[11-23 20:49]** Re: [PATCH v4 21/23] KVM: arm64: Add PKVM_HYP_REQ_SPLIT
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
14. **[11-26 19:58]** Re: [PATCH v4 01/23] KVM: arm64: Prefault host stage-2 entries on
 block split
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
15. **[11-26 20:01]** Re: [PATCH v4 15/23] KVM: arm64: Add a range to pKVM ownership
 selftest
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
16. **[11-26 20:04]** Re: [PATCH v4 21/23] KVM: arm64: Add PKVM_HYP_REQ_SPLIT
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
17. **[11-27 09:19]** Re: [PATCH v4 21/23] KVM: arm64: Add PKVM_HYP_REQ_SPLIT
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
18. **[11-27 09:21]** Re: [PATCH v4 21/23] KVM: arm64: Add PKVM_HYP_REQ_SPLIT
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 11: [PATCH v10 00/13] coco: guest: Add a shared-granule allocator for host-shared memory

**📧 邮件数**: 14 | **👥 参与者**: 5 | **📅 开始时间**: Mon, 16 Nov 2026 14:41:23 +0530

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:3 新:11, 2997 tokens)

#### 📝 邮件列表

1. **[11-16 14:41]** [PATCH v10 00/13] coco: guest: Add a shared-granule allocator for host-shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
2. **[11-16 14:41]** [PATCH v10 01/13] mm: Add an allocator for CoCo shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
3. **[11-16 14:41]** [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
4. **[11-23 11:05]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
5. **[11-23 11:14]** Re: [PATCH v10 01/13] mm: Add an allocator for CoCo shared memory
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
6. **[11-23 11:00]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>
7. **[11-23 18:29]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
8. **[11-24 09:07]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>
9. **[11-24 19:00]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
10. **[11-24 09:46]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>
11. **[11-26 15:52]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
12. **[11-26 12:31]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>
13. **[11-28 22:09]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
14. **[11-28 16:55]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables using CoCo shared memory allocator
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 12: [PATCH v2 0/2] KVM: arm64: nv: Fix stale and duplicate guest S2
 tracking entries

**📧 邮件数**: 14 | **👥 参与者**: 6 | **📅 开始时间**: Mon, 23 Nov 2026 23:26:45 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:14, 5444 tokens)

#### 📝 邮件列表

1. **[11-23 23:26]** [PATCH v2 0/2] KVM: arm64: nv: Fix stale and duplicate guest S2
 tracking entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
2. **[11-23 23:26]** [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Colton Lewis <coltonlewis@google.com>
3. **[11-23 23:26]** [PATCH v2 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2 mapping entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
4. **[11-23 23:32]** Re: [PATCH v2 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2
 mapping entries
   - 发件人: sashiko-bot@kernel.org
5. **[11-24 13:10]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[11-24 20:22]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Colton Lewis <coltonlewis@google.com>
7. **[11-24 20:42]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Marc Zyngier <maz@kernel.org>
8. **[11-24 22:16]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Colton Lewis <coltonlewis@google.com>
9. **[11-25 09:56]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in
 compute_tlb_inval_range()
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
10. **[11-25 16:09]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Marc Zyngier <maz@kernel.org>
11. **[11-27 16:58]** [PATCH v2 0/2] arm64: THPs for systems with pages bigger than 4K
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
12. **[11-27 16:58]** [PATCH v2 1/2] util: Use a memoized value for PAGE_SIZE
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
13. **[11-27 16:58]** [PATCH v2 2/2] arm64: THPs for systems with pages bigger than 4K
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
14. **[11-27 18:39]** Re: [PATCH v2 0/2] arm64: THPs for systems with pages bigger than 4K
   - 发件人: Will Deacon <will@kernel.org>

---

### Thread 13: [PATCH v3 00/11] KVM: arm64: CCA: Prepare Realm memory management

**📧 邮件数**: 10 | **👥 参与者**: 4 | **📅 开始时间**: Mon, 16 Nov 2026 16:43:46 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:9 新:1, 1640 tokens)

#### 📝 邮件列表

1. **[11-16 16:43]** [PATCH v3 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
2. **[11-16 16:43]** [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when preparing memslot
   - 发件人: Steven Price <steven.price@arm.com>
3. **[11-17 14:05]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Fuad Tabba <tabba@google.com>
4. **[11-18 10:34]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
5. **[11-18 11:14]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Steven Price <steven.price@arm.com>
6. **[11-18 12:04]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
7. **[11-18 15:18]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Steven Price <steven.price@arm.com>
8. **[11-19 10:10]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
9. **[11-19 06:54]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Sean Christopherson <seanjc@google.com>
10. **[11-23 11:13]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>

---

### Thread 14: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size

**📧 邮件数**: 9 | **👥 参与者**: 4 | **📅 开始时间**: Mon, 23 Nov 2026 18:23:12 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:9, 2178 tokens)

#### 📝 邮件列表

1. **[11-23 18:23]** [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Marc Zyngier <maz@kernel.org>
2. **[11-23 22:25]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[11-23 19:30]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[11-24 13:53]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
5. **[11-24 16:20]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Leonardo Bras <leo.bras@arm.com>
6. **[11-24 16:38]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[11-24 18:06]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Leonardo Bras <leo.bras@arm.com>
8. **[11-24 19:45]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Marc Zyngier <maz@kernel.org>
9. **[11-25 12:14]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Leonardo Bras <leo.bras@arm.com>

---

### Thread 15: [PATCH v3 0/3] KVM: Bound KVM_PRE_FAULT_MEMORY by the vCPU's dirty ring

**📧 邮件数**: 9 | **👥 参与者**: 3 | **📅 开始时间**: Mon, 23 Nov 2026 11:34:32 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:9, 4699 tokens)

#### 📝 邮件列表

1. **[11-23 11:34]** [PATCH v3 0/3] KVM: Bound KVM_PRE_FAULT_MEMORY by the vCPU's dirty ring
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[11-23 11:34]** [PATCH v3 1/3] KVM: Stop KVM_PRE_FAULT_MEMORY when the vCPU's dirty ring is full
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
3. **[11-23 11:34]** [PATCH v3 2/3] KVM: Warn userspace against ioctls while an exit is pending
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
4. **[11-23 11:34]** [PATCH v3 3/3] KVM: selftests: Test KVM_PRE_FAULT_MEMORY against a full dirty ring
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
5. **[11-23 14:23]** Re: [PATCH v3 0/3] KVM: Bound KVM_PRE_FAULT_MEMORY by the vCPU's dirty ring
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[11-23 15:09]** Re: [PATCH v3 2/3] KVM: Warn userspace against ioctls while an exit
 is pending
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
7. **[11-23 15:23]** Re: [PATCH v3 2/3] KVM: Warn userspace against ioctls while an exit
 is pending
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
8. **[11-23 15:27]** Re: [PATCH v3 1/3] KVM: Stop KVM_PRE_FAULT_MEMORY when the vCPU's
 dirty ring is full
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
9. **[11-23 15:31]** Re: [PATCH v3 2/3] KVM: Warn userspace against ioctls while an exit
 is pending
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>

---

### Thread 16: [PATCH v2 0/3] KVM: arm64: nv: VNCR page in read-only and cacheable PFNMAP memory

**📧 邮件数**: 7 | **👥 参与者**: 4 | **📅 开始时间**: Wed, 25 Nov 2026 02:44:23 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:7, 5603 tokens)

#### 📝 邮件列表

1. **[11-25 02:44]** [PATCH v2 0/3] KVM: arm64: nv: VNCR page in read-only and cacheable PFNMAP memory
   - 发件人: Jia He <justin.he@arm.com>
2. **[11-25 02:44]** [PATCH v2 1/3] KVM: arm64: nv: Inject an SEA when the VNCR walk cannot set the AF
   - 发件人: Jia He <justin.he@arm.com>
3. **[11-25 02:44]** [PATCH v2 2/3] KVM: arm64: selftests: Add a test for VNCR_EL2 translation faults
   - 发件人: Jia He <justin.he@arm.com>
4. **[11-25 02:44]** [PATCH v2 3/3] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Jia He <justin.he@arm.com>
5. **[11-25 03:02]** Re: [PATCH v2 2/3] KVM: arm64: selftests: Add a test for VNCR_EL2
 translation faults
   - 发件人: sashiko-bot@kernel.org
6. **[11-25 07:09]** RE: [PATCH v2 2/3] KVM: arm64: selftests: Add a test for VNCR_EL2
 translation faults
   - 发件人: Justin He <Justin.He@arm.com>
7. **[11-26 16:53]** [PATCH v2 0/3] st64bv0 support in iommu-sva
   - 发件人: Arnd Bergmann <arnd@kernel.org>

---

### Thread 17: [PATCH v3 23/23] s390: Report AEF features to sysfs

**📧 邮件数**: 7 | **👥 参与者**: 3 | **📅 开始时间**: Mon, 23 Nov 2026 14:04:12 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:7, 983 tokens)

#### 📝 邮件列表

1. **[11-23 14:04]** Re: [PATCH v3 23/23] s390: Report AEF features to sysfs
   - 发件人: Janosch Frank <frankja@linux.ibm.com>
2. **[11-24 09:43]** Re: [PATCH v3 23/23] s390: Report AEF features to sysfs
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
3. **[11-25 14:19]** Re: [PATCH v3 03/23] arm64: sysreg: Convert OSLSR to automatic
 register generation
   - 发件人: Joey Gouly <joey.gouly@arm.com>
4. **[11-25 14:29]** Re: [PATCH v3 02/23] KVM: arm64: Extract number of sys_reg_desc into
 a constant
   - 发件人: Joey Gouly <joey.gouly@arm.com>
5. **[11-25 16:30]** Re: [PATCH v3 02/23] KVM: arm64: Extract number of sys_reg_desc into
 a constant
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
6. **[11-25 16:32]** Re: [PATCH v3 03/23] arm64: sysreg: Convert OSLSR to automatic
 register generation
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
7. **[11-26 11:12]** Re: [PATCH v3 02/23] KVM: arm64: Extract number of sys_reg_desc into
 a constant
   - 发件人: Joey Gouly <joey.gouly@arm.com>

---

### Thread 18: [PATCH v3 0/4] KVM: arm64: nv: VNCR page mapping fixes

**📧 邮件数**: 6 | **👥 参与者**: 2 | **📅 开始时间**: Sat, 28 Nov 2026 01:14:43 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:6, 6646 tokens)

#### 📝 邮件列表

1. **[11-28 01:14]** [PATCH v3 0/4] KVM: arm64: nv: VNCR page mapping fixes
   - 发件人: Jia He <justin.he@arm.com>
2. **[11-28 01:14]** [PATCH v3 1/4] KVM: arm64: nv: Locate the VNCR page in the host page from its PA
   - 发件人: Jia He <justin.he@arm.com>
3. **[11-28 01:14]** [PATCH v3 2/4] KVM: arm64: nv: Inject an SEA when the VNCR walk cannot set the AF
   - 发件人: Jia He <justin.he@arm.com>
4. **[11-28 01:14]** [PATCH v3 3/4] KVM: arm64: selftests: Add a test for VNCR_EL2 translation faults
   - 发件人: Jia He <justin.he@arm.com>
5. **[11-28 01:14]** [PATCH v3 4/4] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Jia He <justin.he@arm.com>
6. **[11-29 11:52]** Re: [PATCH v3 1/4] KVM: arm64: nv: Locate the VNCR page in the host page from its PA
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 19: [PATCH v4 0/5] arm64: Add workarounds for FUJITSU-MONAKA CPU

**📧 邮件数**: 6 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 14:36:29 +0900

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:6, 8496 tokens)

#### 📝 邮件列表

1. **[11-27 14:36]** [PATCH v4 0/5] arm64: Add workarounds for FUJITSU-MONAKA CPU
   - 发件人: Tomohiro Misono <misono.tomohiro@fujitsu.com>
2. **[11-27 14:36]** [PATCH v4 1/5] arm64: cputype: Add FUJITSU MONAKA definition
   - 发件人: Tomohiro Misono <misono.tomohiro@fujitsu.com>
3. **[11-27 14:36]** [PATCH v4 2/5] arm64: tlb: Add tlbi workaround for FUJITSU-MONAKA
 Erratum E#030001
   - 发件人: Tomohiro Misono <misono.tomohiro@fujitsu.com>
4. **[11-27 14:36]** [PATCH v4 3/5] perf: arm_pmu: Add workaround for FUJITSU-MONAKA
 Erratum E#030002
   - 发件人: Tomohiro Misono <misono.tomohiro@fujitsu.com>
5. **[11-27 14:36]** [PATCH v4 4/5] irqchip/gicv3: Add workaround for FUJITSU-MONAKA
 Erratum E#030003
   - 发件人: Tomohiro Misono <misono.tomohiro@fujitsu.com>
6. **[11-27 14:36]** [PATCH v4 5/5] arm64: Add workaround to replace WFE with NOP for
 FUJITSU-MONAKA Erratum E#030004
   - 发件人: Tomohiro Misono <misono.tomohiro@fujitsu.com>

---

### Thread 20: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Fri, 27 Nov 2026 20:52:37 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:5, 1493 tokens)

#### 📝 邮件列表

1. **[11-27 20:52]** [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[11-27 18:14]** Re: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting
 an unmasked SError
   - 发件人: sashiko-bot@kernel.org
3. **[11-28 11:59]** Re: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[11-28 15:42]** Re: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an unmasked SError
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
5. **[11-28 20:48]** Re: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 21: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 26 Nov 2026 17:28:29 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:5, 1757 tokens)

#### 📝 邮件列表

1. **[11-26 17:28]** [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
2. **[11-27 11:58]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Leonardo Bras <leo.bras@arm.com>
3. **[11-27 13:09]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
4. **[11-27 07:22]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Usama Arif <usama.arif@linux.dev>
5. **[11-27 17:26]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>

---

### Thread 22: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Wed, 25 Nov 2026 15:26:47 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:5, 1191 tokens)

#### 📝 邮件列表

1. **[11-25 15:26]** [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[11-25 12:40]** Re: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting
 an unmasked SError
   - 发件人: sashiko-bot@kernel.org
3. **[11-25 15:57]** Re: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[11-25 13:52]** Re: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
5. **[11-27 19:23]** Re: [PATCH] KVM: arm64: Drop a pending MMIO access when injecting an
 unmasked SError
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 23: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock

**📧 邮件数**: 4 | **👥 参与者**: 3 | **📅 开始时间**: Fri, 27 Nov 2026 21:27:43 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:4, 1327 tokens)

#### 📝 邮件列表

1. **[11-27 21:27]** [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
2. **[11-28 09:34]** Re: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[11-28 10:23]** Re: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
4. **[11-28 11:27]** Re: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 24: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs

**📧 邮件数**: 4 | **👥 参与者**: 4 | **📅 开始时间**: Thu, 26 Nov 2026 01:42:04 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:4, 3630 tokens)

#### 📝 邮件列表

1. **[11-26 01:42]** [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: Brad Fitzpatrick via B4 Relay <devnull+bradfitz.tailscale.com@kernel.org>
2. **[11-26 02:05]** Re: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: sashiko-bot@kernel.org
3. **[11-26 08:45]** Re: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[11-26 15:15]** Re: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: Brad Fitzpatrick <bradfitz@tailscale.com>

---

### Thread 25: [PATCH RFC v2 0/2] KVM: arm64: CCA: Add MEC policy support for CCA
 Realms

**📧 邮件数**: 4 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 12 Nov 2026 12:36:20 +0900

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:2, 644 tokens)

#### 📝 邮件列表

1. **[11-12 12:36]** [PATCH RFC v2 0/2] KVM: arm64: CCA: Add MEC policy support for CCA
 Realms
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
2. **[11-12 12:36]** [PATCH RFC v2 1/2] KVM: arm64: CCA: Add support for configuring
 the Realm MEC policy
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
3. **[11-24 15:08]** Re: [PATCH RFC v2 1/2] KVM: arm64: CCA: Add support for configuring
 the Realm MEC policy
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
4. **[11-25 12:17]** Re: [PATCH RFC v2 1/2] KVM: arm64: CCA: Add support for configuring
 the Realm MEC policy
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>

---

### Thread 26: [PATCH v3 0/5] arm64: Add workarounds for FUJITSU-MONAKA CPU

**📧 邮件数**: 4 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 19 Nov 2026 18:04:32 +0900

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:3 新:1, 570 tokens)

#### 📝 邮件列表

1. **[11-19 18:04]** [PATCH v3 0/5] arm64: Add workarounds for FUJITSU-MONAKA CPU
   - 发件人: Tomohiro Misono <misono.tomohiro@fujitsu.com>
2. **[11-19 18:04]** [PATCH v3 4/5] irqchip/gicv3: Add workaround for FUJITSU-MONAKA
 Erratum E#030003
   - 发件人: Tomohiro Misono <misono.tomohiro@fujitsu.com>
3. **[11-19 09:21]** Re: [PATCH v3 4/5] irqchip/gicv3: Add workaround for FUJITSU-MONAKA
 Erratum E#030003
   - 发件人: sashiko-bot@kernel.org
4. **[11-24 15:05]** Re: [PATCH v3 4/5] irqchip/gicv3: Add workaround for FUJITSU-MONAKA
 Erratum E#030003
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>

---

### Thread 27: [PATCH kvmtool] arm64: THPs for systems with pages bigger than 4K

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 26 Nov 2026 16:08:51 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 332 tokens)

#### 📝 邮件列表

1. **[11-26 16:08]** Re: [PATCH kvmtool] arm64: THPs for systems with pages bigger than 4K
   - 发件人: Will Deacon <will@kernel.org>
2. **[11-26 20:35]** Re: [PATCH kvmtool] arm64: THPs for systems with pages bigger than 4K
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
3. **[11-27 14:41]** Re: [PATCH kvmtool] arm64: THPs for systems with pages bigger than 4K
   - 发件人: Will Deacon <will@kernel.org>

---

### Thread 28: [PATCH] KVM: arm64: gic-v5: Reject an ID_BITS too large for a linear IST

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 26 Nov 2026 10:00:23 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 1388 tokens)

#### 📝 邮件列表

1. **[11-26 10:00]** [PATCH] KVM: arm64: gic-v5: Reject an ID_BITS too large for a linear IST
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[11-26 12:28]** Re: [PATCH] KVM: arm64: gic-v5: Reject an ID_BITS too large for a
 linear IST
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
3. **[11-26 12:39]** Re: [PATCH] KVM: arm64: gic-v5: Reject an ID_BITS too large for a
 linear IST
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 29: [PATCH] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory

**📧 邮件数**: 3 | **👥 参与者**: 3 | **📅 开始时间**: Tue, 24 Nov 2026 02:53:36 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 1774 tokens)

#### 📝 邮件列表

1. **[11-24 02:53]** [PATCH] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Jia He <justin.he@arm.com>
2. **[11-24 03:08]** Re: [PATCH] KVM: arm64: nv: Allow the L1 VNCR page in cacheable
 PFNMAP memory
   - 发件人: sashiko-bot@kernel.org
3. **[11-24 04:42]** RE: [PATCH] KVM: arm64: nv: Allow the L1 VNCR page in cacheable
 PFNMAP memory
   - 发件人: Justin He <Justin.He@arm.com>

---

### Thread 30: [PATCH] KVM: arm64: nv: Re-inject a stored SError after the exit
 is handled

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Mon, 23 Nov 2026 13:05:17 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 1799 tokens)

#### 📝 邮件列表

1. **[11-23 13:05]** [PATCH] KVM: arm64: nv: Re-inject a stored SError after the exit
 is handled
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[11-23 10:42]** Re: [PATCH] KVM: arm64: nv: Re-inject a stored SError after the
 exit is handled
   - 发件人: sashiko-bot@kernel.org
3. **[11-23 14:08]** Re: [PATCH] KVM: arm64: nv: Re-inject a stored SError after the exit
 is handled
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 31: [PATCH 0/2] KVM: arm64: Fix stage-2 THP mapping on hosts with 2-level page tables

**📧 邮件数**: 3 | **👥 参与者**: 1 | **📅 开始时间**: Mon, 23 Nov 2026 10:35:03 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 2118 tokens)

#### 📝 邮件列表

1. **[11-23 10:35]** [PATCH 0/2] KVM: arm64: Fix stage-2 THP mapping on hosts with 2-level page tables
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[11-23 10:35]** [PATCH 1/2] KVM: arm64: Fix THP block mapping when the PMD level is folded
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
3. **[11-23 10:35]** [PATCH 2/2] KVM: arm64: selftests: Test a THP whose first fault is on a tail page
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 32: [PATCH 17/16] Documentation: kvm: Renumber KVM_CREATE_PLANE and restore the kvm_run label

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 12 Nov 2026 17:29:47 -0700

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 405 tokens)

#### 📝 邮件列表

1. **[11-12 17:29]** [PATCH 17/16] Documentation: kvm: Renumber KVM_CREATE_PLANE and restore the kvm_run label
   - 发件人: David Woodhouse <dwmw2@infradead.org>
2. **[11-29 22:09]** Re: [PATCH 17/16] Documentation: kvm: Renumber KVM_CREATE_PLANE and restore the kvm_run label
   - 发件人: Tanish Desai <tanishdesai37@gmail.com>

---

### Thread 33: [PATCH kvmtool 0/7] Fix --vcpu-affinity

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 26 Nov 2026 17:14:29 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 344 tokens)

#### 📝 邮件列表

1. **[11-26 17:14]** Re: [PATCH kvmtool 0/7] Fix --vcpu-affinity
   - 发件人: Will Deacon <will@kernel.org>
2. **[11-27 11:14]** Re: [PATCH kvmtool 0/7] Fix --vcpu-affinity
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 34: [PATCH] arm64: Use symbolic constants for the ccmp NZCV
 immediates

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Tue, 24 Nov 2026 11:32:53 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 228 tokens)

#### 📝 邮件列表

1. **[11-24 11:32]** Re: [PATCH] arm64: Use symbolic constants for the ccmp NZCV
 immediates
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
2. **[11-27 08:26]** Re: [PATCH] arm64: Use symbolic constants for the ccmp NZCV immediates
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 35: [PATCH kvmtool 1/2] net: dhcp: Fix parsing of resolv.conf

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Tue, 17 Nov 2026 16:10:18 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 349 tokens)

#### 📝 邮件列表

1. **[11-17 16:10]** [PATCH kvmtool 1/2] net: dhcp: Fix parsing of resolv.conf
   - 发件人: Kajetan Puchalski <kajetan.puchalski@arm.com>
2. **[11-26 17:14]** Re: [PATCH kvmtool 1/2] net: dhcp: Fix parsing of resolv.conf
   - 发件人: Will Deacon <will@kernel.org>

---

### Thread 36: [PATCH kvmtool] include: linux/types.h: Add 128-bit integer types

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 13 Nov 2026 15:38:47 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 328 tokens)

#### 📝 邮件列表

1. **[11-13 15:38]** [PATCH kvmtool] include: linux/types.h: Add 128-bit integer types
   - 发件人: Kajetan Puchalski <kajetan.puchalski@arm.com>
2. **[11-26 17:14]** Re: [PATCH kvmtool] include: linux/types.h: Add 128-bit integer types
   - 发件人: Will Deacon <will@kernel.org>

---

### Thread 37: [PATCH] KVM: arm64: Do not free split_page_cache in kvm_arch_flush_shadow_all()

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Tue, 24 Nov 2026 14:49:59 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 1167 tokens)

#### 📝 邮件列表

1. **[11-24 14:49]** [PATCH] KVM: arm64: Do not free split_page_cache in kvm_arch_flush_shadow_all()
   - 发件人: Aashish Sharma <aashish@aashishsharma.net>
2. **[11-26 07:25]** Re: [PATCH] KVM: arm64: Do not free split_page_cache in
 kvm_arch_flush_shadow_all()
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>

---

### Thread 38: [PATCH v10 00/33] ARM64 PMU Partitioning

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 19 Nov 2026 18:51:42 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 365 tokens)

#### 📝 邮件列表

1. **[11-19 18:51]** [PATCH v10 00/33] ARM64 PMU Partitioning
   - 发件人: Colton Lewis <coltonlewis@google.com>
2. **[11-25 15:47]** Re: [PATCH v10 00/33] ARM64 PMU Partitioning
   - 发件人: James Clark <james.clark@linaro.org>

---

### Thread 39: [PATCH] KVM: arm64: selftests: Pin vpmu_counter_access to one CPU

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Wed, 25 Nov 2026 15:36:03 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 583 tokens)

#### 📝 邮件列表

1. **[11-25 15:36]** [PATCH] KVM: arm64: selftests: Pin vpmu_counter_access to one CPU
   - 发件人: James Clark <james.clark@linaro.org>
2. **[11-25 15:42]** Re: [PATCH] KVM: arm64: selftests: Pin vpmu_counter_access to one
 CPU
   - 发件人: sashiko-bot@kernel.org

---

### Thread 40: [PATCH v5] KVM: arm64: Trap guest MPAM accesses whenever MPAM is
 implemented

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Tue, 24 Nov 2026 12:00:06 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 200 tokens)

#### 📝 邮件列表

1. **[11-24 12:00]** Re: [PATCH v5] KVM: arm64: Trap guest MPAM accesses whenever MPAM is
 implemented
   - 发件人: Ben Horgan <ben.horgan@arm.com>
2. **[11-25 09:19]** Re: [PATCH v5] KVM: arm64: Trap guest MPAM accesses whenever MPAM is implemented
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 41: [PATCH] KVM: arm64: nv: Never invalidate less than a page for a
 TTL hint

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Mon, 23 Nov 2026 13:30:16 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 1140 tokens)

#### 📝 邮件列表

1. **[11-23 13:30]** [PATCH] KVM: arm64: nv: Never invalidate less than a page for a
 TTL hint
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[11-23 13:35]** Re: [PATCH] KVM: arm64: nv: Never invalidate less than a page for a TTL hint
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 42: [PATCH] KVM: arm64: nv: Reset MMIO state when committing a nested
 exception

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Mon, 23 Nov 2026 12:47:42 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 1016 tokens)

#### 📝 邮件列表

1. **[11-23 12:47]** [PATCH] KVM: arm64: nv: Reset MMIO state when committing a nested
 exception
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[11-23 10:00]** Re: [PATCH] KVM: arm64: nv: Reset MMIO state when committing a nested exception
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 43: [PATCH v2 00/19] KVM: arm64: selftests: Tests for protected VMs

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Mon,  9 Nov 2026 08:48:35 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 386 tokens)

#### 📝 邮件列表

1. **[11-09 08:48]** [PATCH v2 00/19] KVM: arm64: selftests: Tests for protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[11-23 09:48]** Re: [PATCH v2 00/19] KVM: arm64: selftests: Tests for protected VMs
   - 发件人: Mihai Moldovanu <mmol@google.com>

---

### Thread 44: [PATCH] KVM: arm64: Handle trapped reads of SCTLR2_EL2

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Sat, 28 Nov 2026 21:33:52 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 578 tokens)

#### 📝 邮件列表

1. **[11-28 21:33]** [PATCH] KVM: arm64: Handle trapped reads of SCTLR2_EL2
   - 发件人: Mark Brown <broonie@kernel.org>

---

### Thread 45: [PATCH 6.6.y] KVM: arm64: vgic-v3: take an LPI reference in
 vgic_v3_save_pending_tables

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Sat, 28 Nov 2026 18:28:30 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 1471 tokens)

#### 📝 邮件列表

1. **[11-28 18:28]** [PATCH 6.6.y] KVM: arm64: vgic-v3: take an LPI reference in
 vgic_v3_save_pending_tables
   - 发件人: Dickson Wu via B4 Relay <devnull+dickson.wu.certik.com@kernel.org>

---

### Thread 46: [PATCH v2] arm64: Use symbolic constants for the ccmp NZCV immediates

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 08:41:01 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 1141 tokens)

#### 📝 邮件列表

1. **[11-27 08:41]** [PATCH v2] arm64: Use symbolic constants for the ccmp NZCV immediates
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 47: [PATCH v2 09/16] KVM: arm64: Report faults from S1 walk setup at
 the expected start level

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 11:14:07 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 381 tokens)

#### 📝 邮件列表

1. **[11-27 11:14]** Re: [PATCH v2 09/16] KVM: arm64: Report faults from S1 walk setup at
 the expected start level
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 48: [PATCH] KVM: arm64: remove trailing whitespace in reset path

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Thu, 26 Nov 2026 17:31:12 -0600

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 234 tokens)

#### 📝 邮件列表

1. **[11-26 17:31]** [PATCH] KVM: arm64: remove trailing whitespace in reset path
   - 发件人: Artem Novak <artem122novak@gmail.com>

---

### Thread 49: [PATCH 09/60] kvm: Introduce struct kvm_plane

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Thu, 26 Nov 2026 17:48:46 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 103 tokens)

#### 📝 邮件列表

1. **[11-26 17:48]** Re: [PATCH 09/60] kvm: Introduce struct kvm_plane
   - 发件人: Liam Merwick <liam.merwick@oracle.com>

---

### Thread 50: [PATCH kvmtool 0/5] Fix diagnostics and capability probes for protected VMs

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Thu, 26 Nov 2026 17:14:32 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 262 tokens)

#### 📝 邮件列表

1. **[11-26 17:14]** Re: [PATCH kvmtool 0/5] Fix diagnostics and capability probes for protected VMs
   - 发件人: Will Deacon <will@kernel.org>

---

### Thread 51: [PATCH v2 0/5] KVM: arm64: pkvm: Extend hypervisor entering
 tracing reasons

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 25 Nov 2026 14:26:43 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 157 tokens)

#### 📝 邮件列表

1. **[11-25 14:26]** Re: [PATCH v2 0/5] KVM: arm64: pkvm: Extend hypervisor entering
 tracing reasons
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 52: [PATCH] KVM: arm64: Set PG_mte_tagged before copying MTE tags from userspace

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Tue, 24 Nov 2026 11:02:13 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 1295 tokens)

#### 📝 邮件列表

1. **[11-24 11:02]** [PATCH] KVM: arm64: Set PG_mte_tagged before copying MTE tags from userspace
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 53: [PATCH v5 14/15] KVM: arm64: Document HDBSS buffer size ioctl

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Mon, 23 Nov 2026 17:13:46 +0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 620 tokens)

#### 📝 邮件列表

1. **[11-23 17:13]** Re: [PATCH v5 14/15] KVM: arm64: Document HDBSS buffer size ioctl
   - 发件人: Tian Zheng <zhengtian10@huawei.com>

---

## 📌 RFC

共 20 个 thread

---

### Thread 1: [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for user and
 kernel space

**📧 邮件数**: 60 | **👥 参与者**: 6 | **📅 开始时间**: Tue, 24 Nov 2026 22:14:53 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:60, 170211 tokens)

#### 📝 邮件列表

1. **[11-24 22:14]** [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for user and
 kernel space
   - 发件人: Ian Rogers <irogers@google.com>
2. **[11-24 22:14]** [RFC PATCH v2 01/30] unwind: Add Minimal DWARF CFI bytecode interpreter
   - 发件人: Ian Rogers <irogers@google.com>
3. **[11-24 22:14]** [RFC PATCH v2 02/30] unwind: Add KUnit tests for Minimal DWARF CFI interpreter
   - 发件人: Ian Rogers <irogers@google.com>
4. **[11-24 22:14]** [RFC PATCH v2 03/30] unwind_user: Support Minimal DWARF CFI
 user-space unwinding
   - 发件人: Ian Rogers <irogers@google.com>
5. **[11-24 22:14]** [RFC PATCH v2 04/30] x86: unwind_user: Support Minimal DWARF CFI user unwinding
   - 发件人: Ian Rogers <irogers@google.com>
6. **[11-24 22:14]** [RFC PATCH v2 05/30] scripts: Add min_eh_frame build-time .eh_frame minifier
   - 发件人: Ian Rogers <irogers@google.com>
7. **[11-24 22:14]** [RFC PATCH v2 06/30] kbuild: Wire up CONFIG_UNWINDER_DWARF_CFI_MINIFY
 object pass
   - 发件人: Ian Rogers <irogers@google.com>
8. **[11-24 22:15]** [RFC PATCH v2 07/30] objtool/ibt: Ignore .eh_frame relocations during
 ENDBR validation
   - 发件人: Ian Rogers <irogers@google.com>
9. **[11-24 22:15]** [RFC PATCH v2 08/30] vmlinux.lds.h: Allow architectures to emit
 custom RO_DATA sections
   - 发件人: Ian Rogers <irogers@google.com>
10. **[11-24 22:15]** [RFC PATCH v2 09/30] efi/libstub: Disable unwind tables in x86 and
 RISC-V EFI stubs
   - 发件人: Ian Rogers <irogers@google.com>
11. **[11-24 22:15]** [RFC PATCH v2 10/30] tracing: Skip internal ftrace frames under CONFIG_UNWINDER_DWARF_CFI
   - 发件人: Ian Rogers <irogers@google.com>
12. **[11-24 22:15]** [RFC PATCH v2 11/30] x86: Add DWARF CFI annotations to entry, ftrace,
 frame, and rethook
   - 发件人: Ian Rogers <irogers@google.com>
13. **[11-24 22:15]** [RFC PATCH v2 12/30] x86/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: Ian Rogers <irogers@google.com>
14. **[11-24 22:15]** [RFC PATCH v2 13/30] lib/Kconfig.debug: Allow LATENCYTOP and
 fault-injection filter with DWARF CFI
   - 发件人: Ian Rogers <irogers@google.com>
15. **[11-24 22:15]** [RFC PATCH v2 14/30] arm64: unwind_user: Support Minimal DWARF CFI
 and FP user unwinding
   - 发件人: Ian Rogers <irogers@google.com>
16. **[11-24 22:15]** [RFC PATCH v2 15/30] arm64: Add DWARF CFI annotations to entry,
 ftrace, EFI, BPF, and KASAN
   - 发件人: Ian Rogers <irogers@google.com>
17. **[11-24 22:15]** [RFC PATCH v2 16/30] arm64/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: Ian Rogers <irogers@google.com>
18. **[11-24 22:15]** [RFC PATCH v2 17/30] riscv: unwind_user: Support Minimal DWARF CFI
 and FP user unwinding
   - 发件人: Ian Rogers <irogers@google.com>
19. **[11-24 22:15]** [RFC PATCH v2 18/30] riscv: Add DWARF CFI annotations to entry,
 ftrace, rethook, and BPF JIT
   - 发件人: Ian Rogers <irogers@google.com>
20. **[11-24 22:15]** [RFC PATCH v2 19/30] riscv/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: Ian Rogers <irogers@google.com>
21. **[11-24 22:15]** [RFC PATCH v2 20/30] selftests/perf_events: Add Minimal DWARF CFI
 deferred user unwind test
   - 发件人: Ian Rogers <irogers@google.com>
22. **[11-24 22:15]** [RFC PATCH v2 21/30] scripts: Add eh_frame_min.py .eh_frame coverage
 and size analyzer
   - 发件人: Ian Rogers <irogers@google.com>
23. **[11-24 22:15]** [RFC PATCH v2 22/30] tools headers: Add linux/kmsan-checks.h copy
 from the kernel sources
   - 发件人: Ian Rogers <irogers@google.com>
24. **[11-24 22:15]** [RFC PATCH v2 23/30] tools headers: Add linux/nospec.h copy from the
 kernel sources
   - 发件人: Ian Rogers <irogers@google.com>
25. **[11-24 22:15]** [RFC PATCH v2 24/30] tools headers: Add linux/unwind_dwarf_cfi.h copy
 from the kernel sources
   - 发件人: Ian Rogers <irogers@google.com>
26. **[11-24 22:15]** [RFC PATCH v2 25/30] tools include: Add linux/uaccess.h stub for
 userspace tools
   - 发件人: Ian Rogers <irogers@google.com>
27. **[11-24 22:15]** [RFC PATCH v2 26/30] tools/unwind: Add standalone libLLVM Minimal
 DWARF CFI verifier
   - 发件人: Ian Rogers <irogers@google.com>
28. **[11-24 22:15]** [RFC PATCH v2 27/30] tools/unwind: Add multi-arch symbolic
 instruction lifters for verify_cfi
   - 发件人: Ian Rogers <irogers@google.com>
29. **[11-24 22:15]** [RFC PATCH v2 28/30] tools/unwind: Add CFG instruction abstract
 execution oracle to verify_cfi
   - 发件人: Ian Rogers <irogers@google.com>
30. **[11-24 22:15]** [RFC PATCH v2 29/30] tools/unwind: Add x86-64 ORC cross-check oracle
 to verify_cfi
   - 发件人: Ian Rogers <irogers@google.com>
31. **[11-24 22:15]** [RFC PATCH v2 30/30] MAINTAINERS: Add DWARF CFI stack unwinding entry
   - 发件人: Ian Rogers <irogers@google.com>
32. **[11-25 06:32]** Re: [RFC PATCH v2 01/30] unwind: Add Minimal DWARF CFI bytecode
 interpreter
   - 发件人: sashiko-bot@kernel.org
33. **[11-25 06:32]** Re: [RFC PATCH v2 06/30] kbuild: Wire up
 CONFIG_UNWINDER_DWARF_CFI_MINIFY object pass
   - 发件人: sashiko-bot@kernel.org
34. **[11-25 06:37]** Re: [RFC PATCH v2 26/30] tools/unwind: Add standalone libLLVM
 Minimal DWARF CFI verifier
   - 发件人: sashiko-bot@kernel.org
35. **[11-25 06:38]** Re: [RFC PATCH v2 27/30] tools/unwind: Add multi-arch symbolic
 instruction lifters for verify_cfi
   - 发件人: sashiko-bot@kernel.org
36. **[11-25 06:40]** Re: [RFC PATCH v2 29/30] tools/unwind: Add x86-64 ORC cross-check
 oracle to verify_cfi
   - 发件人: sashiko-bot@kernel.org
37. **[11-25 06:47]** Re: [RFC PATCH v2 19/30] riscv/unwind: Add Minimal DWARF CFI kernel
 unwinder
   - 发件人: sashiko-bot@kernel.org
38. **[11-25 06:47]** Re: [RFC PATCH v2 04/30] x86: unwind_user: Support Minimal DWARF CFI user unwinding
   - 发件人: bot+bpf-ci@kernel.org
39. **[11-25 07:05]** Re: [RFC PATCH v2 02/30] unwind: Add KUnit tests for Minimal DWARF CFI interpreter
   - 发件人: bot+bpf-ci@kernel.org
40. **[11-25 07:05]** Re: [RFC PATCH v2 01/30] unwind: Add Minimal DWARF CFI bytecode interpreter
   - 发件人: bot+bpf-ci@kernel.org
41. **[11-25 07:05]** Re: [RFC PATCH v2 03/30] unwind_user: Support Minimal DWARF CFI user-space unwinding
   - 发件人: bot+bpf-ci@kernel.org
42. **[11-25 07:05]** Re: [RFC PATCH v2 27/30] tools/unwind: Add multi-arch symbolic instruction lifters for verify_cfi
   - 发件人: bot+bpf-ci@kernel.org
43. **[11-25 07:05]** Re: [RFC PATCH v2 21/30] scripts: Add eh_frame_min.py .eh_frame coverage and size analyzer
   - 发件人: bot+bpf-ci@kernel.org
44. **[11-25 07:05]** Re: [RFC PATCH v2 20/30] selftests/perf_events: Add Minimal DWARF CFI deferred user unwind test
   - 发件人: bot+bpf-ci@kernel.org
45. **[11-25 07:05]** Re: [RFC PATCH v2 11/30] x86: Add DWARF CFI annotations to entry, ftrace, frame, and rethook
   - 发件人: bot+bpf-ci@kernel.org
46. **[11-25 07:06]** Re: [RFC PATCH v2 18/30] riscv: Add DWARF CFI annotations to entry, ftrace, rethook, and BPF JIT
   - 发件人: bot+bpf-ci@kernel.org
47. **[11-25 07:06]** Re: [RFC PATCH v2 28/30] tools/unwind: Add CFG instruction abstract execution oracle to verify_cfi
   - 发件人: bot+bpf-ci@kernel.org
48. **[11-25 07:06]** Re: [RFC PATCH v2 15/30] arm64: Add DWARF CFI annotations to entry, ftrace, EFI, BPF, and KASAN
   - 发件人: bot+bpf-ci@kernel.org
49. **[11-25 07:06]** Re: [RFC PATCH v2 26/30] tools/unwind: Add standalone libLLVM Minimal DWARF CFI verifier
   - 发件人: bot+bpf-ci@kernel.org
50. **[11-25 07:06]** Re: [RFC PATCH v2 05/30] scripts: Add min_eh_frame build-time .eh_frame minifier
   - 发件人: bot+bpf-ci@kernel.org
51. **[11-25 07:06]** Re: [RFC PATCH v2 12/30] x86/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: bot+bpf-ci@kernel.org
52. **[11-25 07:06]** Re: [RFC PATCH v2 19/30] riscv/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: bot+bpf-ci@kernel.org
53. **[11-25 07:06]** Re: [RFC PATCH v2 16/30] arm64/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: bot+bpf-ci@kernel.org
54. **[11-25 16:28]** Re: [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for
 user and kernel space
   - 发件人: Gary Guo <gary@garyguo.net>
55. **[11-25 13:22]** Re: [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for
 user and kernel space
   - 发件人: Steven Rostedt <rostedt@goodmis.org>
56. **[11-25 20:52]** Re: [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for user
 and kernel space
   - 发件人: Ian Rogers <irogers@google.com>
57. **[11-27 16:37]** Re: [RFC PATCH v2 01/30] unwind: Add Minimal DWARF CFI bytecode
 interpreter
   - 发件人: Jens Remus <jremus@linux.ibm.com>
58. **[11-27 10:37]** Re: [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for
 user and kernel space
   - 发件人: Steven Rostedt <rostedt@goodmis.org>
59. **[11-27 16:43]** Re: [RFC PATCH v2 12/30] x86/unwind: Add Minimal DWARF CFI kernel
 unwinder
   - 发件人: Jens Remus <jremus@linux.ibm.com>
60. **[11-27 16:45]** Re: [RFC PATCH v2 03/30] unwind_user: Support Minimal DWARF CFI
 user-space unwinding
   - 发件人: Jens Remus <jremus@linux.ibm.com>

---

### Thread 2: [RFC PATCH v1 00/11] unwind: Minimal DWARF CFI stack unwinding for
 x86, arm64, and riscv

**📧 邮件数**: 25 | **👥 参与者**: 3 | **📅 开始时间**: Sun, 22 Nov 2026 15:57:46 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:11 新:14, 14116 tokens)

#### 📝 邮件列表

1. **[11-22 15:57]** [RFC PATCH v1 00/11] unwind: Minimal DWARF CFI stack unwinding for
 x86, arm64, and riscv
   - 发件人: Ian Rogers <irogers@google.com>
2. **[11-22 15:57]** [RFC PATCH v1 01/11] unwind: Add Minimal DWARF CFI bytecode
 interpreter and KUnit tests
   - 发件人: Ian Rogers <irogers@google.com>
3. **[11-22 15:57]** [RFC PATCH v1 02/11] unwind_user: Support Minimal DWARF CFI
 user-space unwinding
   - 发件人: Ian Rogers <irogers@google.com>
4. **[11-22 15:57]** [RFC PATCH v1 03/11] scripts, unwind: Add build-time .eh_frame minifier
   - 发件人: Ian Rogers <irogers@google.com>
5. **[11-22 15:57]** [RFC PATCH v1 05/11] x86/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: Ian Rogers <irogers@google.com>
6. **[11-22 15:57]** [RFC PATCH v1 06/11] arm64: unwind_user: Support Minimal DWARF CFI
 and FP user unwinding
   - 发件人: Ian Rogers <irogers@google.com>
7. **[11-22 15:57]** [RFC PATCH v1 07/11] arm64/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: Ian Rogers <irogers@google.com>
8. **[11-22 15:57]** [RFC PATCH v1 08/11] riscv: unwind_user: Support Minimal DWARF CFI
 and FP user unwinding
   - 发件人: Ian Rogers <irogers@google.com>
9. **[11-22 15:57]** [RFC PATCH v1 09/11] riscv/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: Ian Rogers <irogers@google.com>
10. **[11-22 15:57]** [RFC PATCH v1 10/11] selftests/perf_events: Add Minimal DWARF CFI
 deferred user unwind test
   - 发件人: Ian Rogers <irogers@google.com>
11. **[11-22 15:57]** [RFC PATCH v1 11/11] scripts: Add eh_frame_min.py .eh_frame coverage
 and size analyzer
   - 发件人: Ian Rogers <irogers@google.com>
12. **[11-23 00:11]** Re: [RFC PATCH v1 01/11] unwind: Add Minimal DWARF CFI bytecode
 interpreter and KUnit tests
   - 发件人: sashiko-bot@kernel.org
13. **[11-23 00:11]** Re: [RFC PATCH v1 02/11] unwind_user: Support Minimal DWARF CFI
 user-space unwinding
   - 发件人: sashiko-bot@kernel.org
14. **[11-23 00:16]** Re: [RFC PATCH v1 06/11] arm64: unwind_user: Support Minimal DWARF
 CFI and FP user unwinding
   - 发件人: sashiko-bot@kernel.org
15. **[11-23 00:24]** Re: [RFC PATCH v1 09/11] riscv/unwind: Add Minimal DWARF CFI kernel
 unwinder
   - 发件人: sashiko-bot@kernel.org
16. **[11-23 00:24]** Re: [RFC PATCH v1 07/11] arm64/unwind: Add Minimal DWARF CFI kernel
 unwinder
   - 发件人: sashiko-bot@kernel.org
17. **[11-23 00:39]** Re: [RFC PATCH v1 08/11] riscv: unwind_user: Support Minimal DWARF CFI and FP user unwinding
   - 发件人: bot+bpf-ci@kernel.org
18. **[11-23 00:39]** Re: [RFC PATCH v1 11/11] scripts: Add eh_frame_min.py .eh_frame coverage and size analyzer
   - 发件人: bot+bpf-ci@kernel.org
19. **[11-23 00:39]** Re: [RFC PATCH v1 02/11] unwind_user: Support Minimal DWARF CFI user-space unwinding
   - 发件人: bot+bpf-ci@kernel.org
20. **[11-23 00:40]** Re: [RFC PATCH v1 01/11] unwind: Add Minimal DWARF CFI bytecode interpreter and KUnit tests
   - 发件人: bot+bpf-ci@kernel.org
21. **[11-23 00:40]** Re: [RFC PATCH v1 10/11] selftests/perf_events: Add Minimal DWARF CFI deferred user unwind test
   - 发件人: bot+bpf-ci@kernel.org
22. **[11-23 00:40]** Re: [RFC PATCH v1 03/11] scripts, unwind: Add build-time .eh_frame minifier
   - 发件人: bot+bpf-ci@kernel.org
23. **[11-23 00:56]** Re: [RFC PATCH v1 05/11] x86/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: bot+bpf-ci@kernel.org
24. **[11-23 00:56]** Re: [RFC PATCH v1 07/11] arm64/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: bot+bpf-ci@kernel.org
25. **[11-23 00:56]** Re: [RFC PATCH v1 09/11] riscv/unwind: Add Minimal DWARF CFI kernel unwinder
   - 发件人: bot+bpf-ci@kernel.org

---

### Thread 3: [RFC v2 00/13] arm64: Add support for TLBI domains

**📧 邮件数**: 16 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 26 Nov 2026 11:49:23 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:16, 19353 tokens)

#### 📝 邮件列表

1. **[11-26 11:49]** [RFC v2 00/13] arm64: Add support for TLBI domains
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
2. **[11-26 11:49]** [RFC v2 01/13] arm64: sysreg: Add definitions for TLBID
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
3. **[11-26 11:49]** [RFC v2 02/13] arm64: boot: Handle TLBID boot requirements
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
4. **[11-26 11:49]** [RFC v2 03/13] arm64: Detect TLBID
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
5. **[11-26 11:49]** [RFC v2 04/13] KVM: arm64: Hide TLBID from guest sysregs
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
6. **[11-26 11:49]** [RFC v2 05/13] KVM: arm64: Hide TLBID from guest instructions
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
7. **[11-26 11:49]** [RFC v2 06/13] ACPICA: Add TLBI table definition
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
8. **[11-26 11:49]** [RFC v2 07/13] ACPI: TLBI: Parse domains from table
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
9. **[11-26 11:49]** [RFC v2 08/13] arm64: tlbid: Set up CPU domain bitmaps
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
10. **[11-26 11:49]** [RFC v2 09/13] efi/arm: Check return value of init_new_context()
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
11. **[11-26 11:49]** [RFC v2 10/13] arm64: tlbid: Track the TLBI domain of a task
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
12. **[11-26 11:49]** [RFC v2 11/13] arm64: Support TLBIP instructions
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
13. **[11-26 11:49]** [RFC v2 12/13] arm64: tlbid: Pass domain to TLBI instructions
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
14. **[11-26 11:49]** [RFC v2 13/13] arm64: tlbid: Add documentation
   - 发件人: =?UTF-8?q?Kristina=20Mart=C5=A1enko?= <kristina.martsenko@arm.com>
15. **[11-26 12:04]** Re: [RFC v2 07/13] ACPI: TLBI: Parse domains from table
   - 发件人: sashiko-bot@kernel.org
16. **[11-26 12:06]** Re: [RFC v2 11/13] arm64: Support TLBIP instructions
   - 发件人: sashiko-bot@kernel.org

---

### Thread 4: [RFC PATCH 0/6] KVM: arm64: nv: Grow the shadow S2 MMU pool on demand

**📧 邮件数**: 12 | **👥 参与者**: 3 | **📅 开始时间**: Tue, 24 Nov 2026 13:12:12 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:12, 11588 tokens)

#### 📝 邮件列表

1. **[11-24 13:12]** [RFC PATCH 0/6] KVM: arm64: nv: Grow the shadow S2 MMU pool on demand
   - 发件人: Nathan Chen <nathanc@nvidia.com>
2. **[11-24 13:12]** [RFC PATCH 1/6] KVM: arm64: nv: Allocate shadow S2 MMUs in blocks
   - 发件人: Nathan Chen <nathanc@nvidia.com>
3. **[11-24 13:12]** [RFC PATCH 2/6] KVM: arm64: nv: Pick the shadow S2 MMU to recycle with a clock
   - 发件人: Nathan Chen <nathanc@nvidia.com>
4. **[11-24 13:12]** [RFC PATCH 3/6] KVM: arm64: Add kvm_arm_vmid_nr_usable()
   - 发件人: Nathan Chen <nathanc@nvidia.com>
5. **[11-24 13:12]** [RFC PATCH 4/6] KVM: arm64: nv: Grow the shadow S2 MMU pool on demand
   - 发件人: Nathan Chen <nathanc@nvidia.com>
6. **[11-24 13:12]** [RFC PATCH 5/6] KVM: arm64: nv: Park grown MMUs on ALLE1 and reactivate them on demand
   - 发件人: Nathan Chen <nathanc@nvidia.com>
7. **[11-24 13:12]** [RFC PATCH 6/6] KVM: arm64: nv: Park shadow S2 MMUs emptied by a guest range invalidation
   - 发件人: Nathan Chen <nathanc@nvidia.com>
8. **[11-24 21:34]** Re: [RFC PATCH 4/6] KVM: arm64: nv: Grow the shadow S2 MMU pool on
 demand
   - 发件人: sashiko-bot@kernel.org
9. **[11-24 21:36]** Re: [RFC PATCH 5/6] KVM: arm64: nv: Park grown MMUs on ALLE1 and
 reactivate them on demand
   - 发件人: sashiko-bot@kernel.org
10. **[11-24 21:42]** Re: [RFC PATCH 6/6] KVM: arm64: nv: Park shadow S2 MMUs emptied by
 a guest range invalidation
   - 发件人: sashiko-bot@kernel.org
11. **[11-24 14:29]** Re: [RFC PATCH 0/6] KVM: arm64: nv: Grow the shadow S2 MMU pool on
 demand
   - 发件人: Oliver Upton <oupton@kernel.org>
12. **[11-25 14:36]** Re: [RFC PATCH 0/6] KVM: arm64: nv: Grow the shadow S2 MMU pool on
 demand
   - 发件人: Nathan Chen <nathanc@nvidia.com>

---

### Thread 5: [RFC PATCH v7 07/28] KVM: arm64: Add KVM_ARM_VCPU_SPE VCPU
 feature

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 12 Nov 2026 17:18:49 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:1, 445 tokens)

#### 📝 邮件列表

1. **[11-12 17:18]** Re: [RFC PATCH v7 07/28] KVM: arm64: Add KVM_ARM_VCPU_SPE VCPU
 feature
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>
2. **[11-16 17:59]** Re: [RFC PATCH v7 07/28] KVM: arm64: Add KVM_ARM_VCPU_SPE VCPU
 feature
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
3. **[11-27 15:02]** Re: [RFC PATCH v7 07/28] KVM: arm64: Add KVM_ARM_VCPU_SPE VCPU
 feature
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 6: [RFC PATCH v7 05/28] perf: arm_spe_pmu: Add PMBIDR_EL1 and
 PMSIDR_EL1 to struct arm_spe_pmu

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Wed, 11 Nov 2026 17:20:08 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:1, 428 tokens)

#### 📝 邮件列表

1. **[11-11 17:20]** Re: [RFC PATCH v7 05/28] perf: arm_spe_pmu: Add PMBIDR_EL1 and
 PMSIDR_EL1 to struct arm_spe_pmu
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>
2. **[11-16 17:56]** Re: [RFC PATCH v7 05/28] perf: arm_spe_pmu: Add PMBIDR_EL1 and
 PMSIDR_EL1 to struct arm_spe_pmu
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
3. **[11-27 14:59]** Re: [RFC PATCH v7 05/28] perf: arm_spe_pmu: Add PMBIDR_EL1 and
 PMSIDR_EL1 to struct arm_spe_pmu
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 7: [RFC PATCH v7 06/28] KVM: arm64: Add KVM_CAP_ARM_SPE capability

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 12 Nov 2026 15:34:15 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:1, 485 tokens)

#### 📝 邮件列表

1. **[11-12 15:34]** Re: [RFC PATCH v7 06/28] KVM: arm64: Add KVM_CAP_ARM_SPE capability
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>
2. **[11-16 18:29]** Re: [RFC PATCH v7 06/28] KVM: arm64: Add KVM_CAP_ARM_SPE capability
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
3. **[11-27 14:58]** Re: [RFC PATCH v7 06/28] KVM: arm64: Add KVM_CAP_ARM_SPE capability
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 8: [RFC PATCH v7 13/28] KVM: arm64: Add SPE VCPU device attribute
 to set the SPE device

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 15:10:28 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 461 tokens)

#### 📝 邮件列表

1. **[11-27 15:10]** Re: [RFC PATCH v7 13/28] KVM: arm64: Add SPE VCPU device attribute
 to set the SPE device
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 9: [RFC PATCH v7 12/28] KVM: arm64: Add SPE VCPU device attribute
 to set the interrupt number

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 15:07:15 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 235 tokens)

#### 📝 邮件列表

1. **[11-27 15:07]** Re: [RFC PATCH v7 12/28] KVM: arm64: Add SPE VCPU device attribute
 to set the interrupt number
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 10: [RFC PATCH v7 12/28] KVM: arm64: Add SPE VCPU device attribute
 to set the interrupt number

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 15:06:45 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 529 tokens)

#### 📝 邮件列表

1. **[11-27 15:06]** Re: [RFC PATCH v7 12/28] KVM: arm64: Add SPE VCPU device attribute
 to set the interrupt number
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 11: [RFC PATCH v7 11/28] KVM: arm64: Add a new VCPU device control
 group for SPE

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 15:05:25 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 138 tokens)

#### 📝 邮件列表

1. **[11-27 15:05]** Re: [RFC PATCH v7 11/28] KVM: arm64: Add a new VCPU device control
 group for SPE
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 12: [RFC PATCH v7 08/28] HACK! KVM: arm64: Disable SPE
 virtualization if protected KVM is enabled

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 15:04:42 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 421 tokens)

#### 📝 邮件列表

1. **[11-27 15:04]** Re: [RFC PATCH v7 08/28] HACK! KVM: arm64: Disable SPE
 virtualization if protected KVM is enabled
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>

---

### Thread 13: [RFC PATCH v2 0/3] Set DBM bit on writable pages

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 25 Nov 2026 14:47:27 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 89 tokens)

#### 📝 邮件列表

1. **[11-25 14:47]** Re: [RFC PATCH v2 0/3] Set DBM bit on writable pages
   - 发件人: Leonardo Bras <leo.bras@arm.com>

---

### Thread 14: [RFC PATCH v2 15/15] misc/arm-cla: Add vfio-mdev user interface

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 25 Nov 2026 13:50:46 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 318 tokens)

#### 📝 邮件列表

1. **[11-25 13:50]** Re: [RFC PATCH v2 15/15] misc/arm-cla: Add vfio-mdev user interface
   - 发件人: Linus Walleij <linusw@kernel.org>

---

### Thread 15: [RFC PATCH v2 15/15] misc/arm-cla: Add vfio-mdev user interface

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 25 Nov 2026 13:42:59 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 638 tokens)

#### 📝 邮件列表

1. **[11-25 13:42]** Re: [RFC PATCH v2 15/15] misc/arm-cla: Add vfio-mdev user interface
   - 发件人: Linus Walleij <linusw@kernel.org>

---

### Thread 16: [RFC PATCH v2 00/15] Arm Core Local Accelerator Driver

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 25 Nov 2026 11:26:46 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 428 tokens)

#### 📝 邮件列表

1. **[11-25 11:26]** Re: [RFC PATCH v2 00/15] Arm Core Local Accelerator Driver
   - 发件人: Linus Walleij <linusw@kernel.org>

---

### Thread 17: [RFC PATCH v2 14/15] misc/arm-cla: Support exclusive context assignment

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 25 Nov 2026 11:09:07 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 261 tokens)

#### 📝 邮件列表

1. **[11-25 11:09]** Re: [RFC PATCH v2 14/15] misc/arm-cla: Support exclusive context assignment
   - 发件人: Linus Walleij <linusw@kernel.org>

---

### Thread 18: [RFC PATCH v2 13/15] misc/arm-cla: Add stage-2 MTC and VM context switch

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 25 Nov 2026 00:52:40 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 395 tokens)

#### 📝 邮件列表

1. **[11-25 00:52]** Re: [RFC PATCH v2 13/15] misc/arm-cla: Add stage-2 MTC and VM context switch
   - 发件人: Linus Walleij <linusw@kernel.org>

---

### Thread 19: [RFC PATCH v2 09/15] misc/arm-cla: Add userspace interface

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Tue, 24 Nov 2026 22:40:28 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 667 tokens)

#### 📝 邮件列表

1. **[11-24 22:40]** Re: [RFC PATCH v2 09/15] misc/arm-cla: Add userspace interface
   - 发件人: Linus Walleij <linusw@kernel.org>

---

### Thread 20: [RFC 11/12] arm64: tlbid: Pass domain to TLBI instructions

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Mon, 23 Nov 2026 15:55:20 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 200 tokens)

#### 📝 邮件列表

1. **[11-23 15:55]** Re: [RFC 11/12] arm64: tlbid: Pass domain to TLBI instructions
   - 发件人: Kristina =?utf-8?Q?Mart=C5=A1enko?= <kristina.martsenko@arm.com>

---

