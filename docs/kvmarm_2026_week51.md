# KVMARM 邮件列表 AI 总结报告

**生成时间**: 2026-12-21 04:09:46

**分析周期**: 最近 7 天

## 📊 总体统计

- **总邮件数**: 420
- **总 Thread 数**: 47
- **大型 Thread** (>20封): 7 个

### 分类分布

- **PATCH**: 41 threads (402 邮件)
- **RFC**: 3 threads (5 邮件)
- **Bug Report**: 1 threads (3 邮件)
- **GIT PULL**: 2 threads (10 邮件)

---

## 📌 PATCH

共 41 个 thread

---

### Thread 1: [PATCH v12 00/37] coco: guest: Add a shared-granule allocator for host-shared memory

**📧 邮件数**: 71 | **👥 参与者**: 8 | **📅 开始时间**: Wed, 16 Dec 2026 11:07:30 +0530

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:71, 50409 tokens)

#### 📝 邮件列表

1. **[12-16 11:07]** [PATCH v12 00/37] coco: guest: Add a shared-granule allocator for host-shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
2. **[12-16 11:07]** [PATCH v12 01/37] MAINTAINERS: Add CoCo memory sharing and encryption entry
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
3. **[12-16 11:07]** [PATCH v12 02/37] mm: Add an allocator for CoCo shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
4. **[12-16 11:07]** [PATCH v12 03/37] x86/mm: Use the non-zeroing decryption helper for VGA mappings
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
5. **[12-16 11:07]** [PATCH v12 04/37] s390/mm: Clear memory before making it shared
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
6. **[12-16 11:07]** [PATCH v12 05/37] powerpc/pseries: Clear memory after making it shared
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
7. **[12-16 11:07]** [PATCH v12 06/37] arm64: Zero memory during private-to-shared transitions
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
8. **[12-16 11:07]** [PATCH v12 07/37] x86: Preserve nonzeroing behavior for SME mappings
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
9. **[12-16 11:07]** [PATCH v12 08/37] x86/sev: Preserve nonzeroing behavior for guest request buffers
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
10. **[12-16 11:07]** [PATCH v12 09/37] x86/mm: Clear memory after successful decryption transitions
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
11. **[12-16 11:07]** [PATCH v12 10/37] mm: Document zeroing by set_memory_decrypted() and update the fallback
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
12. **[12-16 11:07]** [PATCH v12 11/37] drivers: hv: Remove redundant clearing after decryption
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
13. **[12-16 11:07]** [PATCH v12 12/37] dma-direct: Avoid redundant clearing of shared allocations
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
14. **[12-16 11:07]** [PATCH v12 13/37] mm: Avoid zeroing CoCo shared allocations twice
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
15. **[12-16 11:07]** [PATCH v12 14/37] drivers: hv: Allocate shared VMBus chunks with alloc_cc_shared_node
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
16. **[12-16 11:07]** [PATCH v12 15/37] virt: tdx-guest: Allocate quote buffer with alloc_cc_shared
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
17. **[12-16 11:07]** [PATCH v12 16/37] x86/kvmclock: Allocate clock memory with alloc_cc_shared
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
18. **[12-16 11:07]** [PATCH v12 17/37] ptp: kvm: Allocate clock pairing buffer with alloc_cc_shared
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
19. **[12-16 11:07]** [PATCH v12 18/37] virt: sev-guest: Allocate certificate buffer with alloc_cc_shared
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
20. **[12-16 11:07]** [PATCH v12 19/37] irqchip/gic-v3-its: Resolve the default NUMA node explicitly
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
21. **[12-16 11:07]** [PATCH v12 20/37] irqchip/gic-v3-its: Allocate shared tables using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
22. **[12-16 11:07]** [PATCH v12 21/37] dma-contiguous: Prepare allocation and free interfaces for shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
23. **[12-16 11:07]** [PATCH v12 22/37] dma-contiguous: Enforce shared-granule alignment and page counts
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
24. **[12-16 11:07]** [PATCH v12 23/37] dma-contiguous: Support allocations without a device
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
25. **[12-16 11:07]** [PATCH v12 24/37] dma-contiguous: Allocate shared CMA memory based on DMA attributes
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
26. **[12-16 11:07]** [PATCH v12 25/37] dma-pool: Use CoCo shared allocation helpers for atomic pools
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
27. **[12-16 11:07]** [PATCH v12 26/37] dma-direct: Add __dma_direct_free_pages()
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
28. **[12-16 11:07]** [PATCH v12 27/37] dma-contiguous: Identify shared CMA allocations before release
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
29. **[12-16 11:07]** [PATCH v12 28/37] dma-direct: Use CoCo shared allocation and release
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
30. **[12-16 11:07]** [PATCH v12 29/37] swiotlb: Use the shared allocator for dynamic pools
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
31. **[12-16 11:08]** [PATCH v12 30/37] swiotlb: Use the shared allocator for the late default pool
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
32. **[12-16 11:08]** [PATCH v12 31/37] swiotlb: Align early pools to the CoCo sharing granule
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
33. **[12-16 11:08]** [PATCH v12 32/37] swiotlb: Use CoCo transition helpers for early pools
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
34. **[12-16 11:08]** [PATCH v12 33/37] swiotlb: Avoid redundant clearing of shared pools
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
35. **[12-16 11:08]** [PATCH v12 34/37] swiotlb: Reject misaligned restricted DMA pools for CoCo guests
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
36. **[12-16 11:08]** [PATCH v12 35/37] dma-buf: system_heap: Limit scatterlist entries to the buffer size
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
37. **[12-16 11:08]** [PATCH v12 36/37] dma-buf: system_heap: Allocate shared buffers using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
38. **[12-16 11:08]** [PATCH v12 37/37] swiotlb: Make rounded early pool capacity allocatable
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
39. **[12-15 23:19]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
40. **[12-16 14:05]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
41. **[12-16 08:33]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Dave Hansen <dave.hansen@intel.com>
42. **[12-16 22:40]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
43. **[12-16 14:59]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Jason Gunthorpe <jgg@nvidia.com>
44. **[12-16 11:11]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Dave Hansen <dave.hansen@intel.com>
45. **[12-16 18:42]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
46. **[12-17 05:47]** Re: [PATCH v12 02/37] mm: Add an allocator for CoCo shared memory
   - 发件人: sashiko-bot@kernel.org
47. **[12-17 05:47]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: sashiko-bot@kernel.org
48. **[12-17 05:47]** Re: [PATCH v12 10/37] mm: Document zeroing by
 set_memory_decrypted() and update the fallback
   - 发件人: sashiko-bot@kernel.org
49. **[12-17 05:47]** Re: [PATCH v12 11/37] drivers: hv: Remove redundant clearing after
 decryption
   - 发件人: sashiko-bot@kernel.org
50. **[12-17 05:47]** Re: [PATCH v12 14/37] drivers: hv: Allocate shared VMBus chunks
 with alloc_cc_shared_node
   - 发件人: sashiko-bot@kernel.org
51. **[12-17 05:47]** Re: [PATCH v12 15/37] virt: tdx-guest: Allocate quote buffer with
 alloc_cc_shared
   - 发件人: sashiko-bot@kernel.org
52. **[12-17 05:47]** Re: [PATCH v12 20/37] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: sashiko-bot@kernel.org
53. **[12-17 05:47]** Re: [PATCH v12 21/37] dma-contiguous: Prepare allocation and free
 interfaces for shared memory
   - 发件人: sashiko-bot@kernel.org
54. **[12-17 05:48]** Re: [PATCH v12 25/37] dma-pool: Use CoCo shared allocation helpers
 for atomic pools
   - 发件人: sashiko-bot@kernel.org
55. **[12-17 05:48]** Re: [PATCH v12 28/37] dma-direct: Use CoCo shared allocation and
 release
   - 发件人: sashiko-bot@kernel.org
56. **[12-17 05:48]** Re: [PATCH v12 29/37] swiotlb: Use the shared allocator for dynamic
 pools
   - 发件人: sashiko-bot@kernel.org
57. **[12-17 05:48]** Re: [PATCH v12 30/37] swiotlb: Use the shared allocator for the
 late default pool
   - 发件人: sashiko-bot@kernel.org
58. **[12-17 05:48]** Re: [PATCH v12 33/37] swiotlb: Avoid redundant clearing of shared
 pools
   - 发件人: sashiko-bot@kernel.org
59. **[12-17 05:48]** Re: [PATCH v12 36/37] dma-buf: system_heap: Allocate shared buffers
 using CoCo shared memory allocator
   - 发件人: sashiko-bot@kernel.org
60. **[12-17 05:48]** Re: [PATCH v12 37/37] swiotlb: Make rounded early pool capacity
 allocatable
   - 发件人: sashiko-bot@kernel.org
61. **[12-17 12:20]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
62. **[12-17 14:04]** Re: [PATCH v12 00/37] coco: guest: Add a shared-granule allocator for
 host-shared memory
   - 发件人: David Hildenbrand (Arm) <david@kernel.org>
63. **[12-17 06:51]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Dave Hansen <dave.hansen@intel.com>
64. **[12-17 21:12]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
65. **[12-17 21:15]** Re: [PATCH v12 00/37] coco: guest: Add a shared-granule allocator
 for host-shared memory
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
66. **[12-18 16:47]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
67. **[12-18 17:13]** Re: [PATCH v12 20/37] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
68. **[12-18 10:45]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
69. **[12-19 11:42]** Re: [PATCH v12 09/37] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
70. **[12-19 12:40]** Re: [PATCH v12 20/37] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
71. **[12-19 22:13]** Re: [PATCH v12 20/37] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>

---

### Thread 2: [PATCH v7 00/11] KVM: arm64: CCA: Prepare Realm memory management

**📧 邮件数**: 35 | **👥 参与者**: 6 | **📅 开始时间**: Thu, 10 Dec 2026 11:07:10 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:15 新:20, 5991 tokens)

#### 📝 邮件列表

1. **[12-10 11:07]** [PATCH v7 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
2. **[12-10 11:07]** [PATCH v7 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
3. **[12-10 11:07]** [PATCH v7 08/11] KVM: arm64: CCA: Advertise private memory support for Realms
   - 发件人: Steven Price <steven.price@arm.com>
4. **[12-10 11:07]** [PATCH v7 09/11] KVM: arm64: Select protected VM behaviour by VM flavour
   - 发件人: Steven Price <steven.price@arm.com>
5. **[12-10 11:07]** [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of memory
   - 发件人: Steven Price <steven.price@arm.com>
6. **[12-10 11:07]** [PATCH v7 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU operations
   - 发件人: Steven Price <steven.price@arm.com>
7. **[12-10 11:26]** Re: [PATCH v7 08/11] KVM: arm64: CCA: Advertise private memory
 support for Realms
   - 发件人: sashiko-bot@kernel.org
8. **[12-10 11:39]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: sashiko-bot@kernel.org
9. **[12-10 22:28]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
10. **[12-10 15:34]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
11. **[12-10 16:23]** Re: [PATCH v7 08/11] KVM: arm64: CCA: Advertise private memory
 support for Realms
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
12. **[12-11 10:34]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
13. **[12-11 10:19]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
14. **[12-11 19:40]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
15. **[12-11 16:11]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Steven Price <steven.price@arm.com>
16. **[12-14 09:52]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
17. **[12-14 10:12]** Re: [PATCH v7 08/11] KVM: arm64: CCA: Advertise private memory
 support for Realms
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
18. **[12-14 10:20]** Re: [PATCH v7 09/11] KVM: arm64: Select protected VM behaviour by VM
 flavour
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
19. **[12-14 10:39]** Re: [PATCH v7 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
20. **[12-14 12:19]** Re: [PATCH v7 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
21. **[12-14 08:37]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of memory
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
22. **[12-14 17:41]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
23. **[12-14 08:58]** Re: [PATCH v7 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU operations
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
24. **[12-14 09:26]** Re: [PATCH v7 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
25. **[12-14 09:41]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
26. **[12-14 09:48]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of memory
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
27. **[12-14 16:01]** Re: [PATCH v7 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Abhishek Kumar Gupta <abhishek.gupta@oss.qualcomm.com>
28. **[12-14 13:51]** Re: [PATCH v7 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
29. **[12-14 13:51]** Re: [PATCH v7 08/11] KVM: arm64: CCA: Advertise private memory
 support for Realms
   - 发件人: Steven Price <steven.price@arm.com>
30. **[12-14 13:51]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Steven Price <steven.price@arm.com>
31. **[12-14 13:52]** Re: [PATCH v7 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: Steven Price <steven.price@arm.com>
32. **[12-14 13:52]** Re: [PATCH v7 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: Steven Price <steven.price@arm.com>
33. **[12-14 19:14]** Re: [PATCH v7 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
34. **[12-17 12:21]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
35. **[12-17 21:56]** Re: [PATCH v7 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>

---

### Thread 3: [PATCH v8 00/12] KVM: arm64: CCA: Prepare Realm memory management

**📧 邮件数**: 33 | **👥 参与者**: 4 | **📅 开始时间**: Wed, 16 Dec 2026 16:17:34 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:33, 28209 tokens)

#### 📝 邮件列表

1. **[12-16 16:17]** [PATCH v8 00/12] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
2. **[12-16 16:17]** [PATCH v8 01/12] KVM: arm64: Reject stage-2 access flag faults for protected VMs
   - 发件人: Steven Price <steven.price@arm.com>
3. **[12-16 16:17]** [PATCH v8 02/12] KVM: arm64: CCA: Introduce Realms
   - 发件人: Steven Price <steven.price@arm.com>
4. **[12-16 16:17]** [PATCH v8 03/12] KVM: arm64: Pass range filter to stage2_unmap_range
   - 发件人: Steven Price <steven.price@arm.com>
5. **[12-16 16:17]** [PATCH v8 04/12] KVM: arm64: Dispatch stage-2 destruction by VM flavor
   - 发件人: Steven Price <steven.price@arm.com>
6. **[12-16 16:17]** [PATCH v8 05/12] KVM: arm64: CCA: Add basic infrastructure for creating a realm
   - 发件人: Steven Price <steven.price@arm.com>
7. **[12-16 16:17]** [PATCH v8 06/12] KVM: arm64: CCA: Add Realm RTT mapping and invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
8. **[12-16 16:17]** [PATCH v8 07/12] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
9. **[12-16 16:17]** [PATCH v8 08/12] KVM: arm64: CCA: Restrict Realm memslots to the lower IPA half
   - 发件人: Steven Price <steven.price@arm.com>
10. **[12-16 16:17]** [PATCH v8 09/12] KVM: arm64: CCA: Advertise private memory support for Realms
   - 发件人: Steven Price <steven.price@arm.com>
11. **[12-16 16:17]** [PATCH v8 10/12] KVM: arm64: Select protected VM behaviour by VM flavour
   - 发件人: Steven Price <steven.price@arm.com>
12. **[12-16 16:17]** [PATCH v8 11/12] KVM: arm64: CCA: Support runtime faulting of memory
   - 发件人: Steven Price <steven.price@arm.com>
13. **[12-16 16:17]** [PATCH v8 12/12] KVM: arm64: CCA: Add Realm stage-2 MMU operations
   - 发件人: Steven Price <steven.price@arm.com>
14. **[12-16 16:30]** Re: [PATCH v8 05/12] KVM: arm64: CCA: Add basic infrastructure for
 creating a realm
   - 发件人: sashiko-bot@kernel.org
15. **[12-16 16:39]** Re: [PATCH v8 07/12] KVM: arm64: CCA: Destroy RTTs
   - 发件人: sashiko-bot@kernel.org
16. **[12-16 16:40]** Re: [PATCH v8 09/12] KVM: arm64: CCA: Advertise private memory
 support for Realms
   - 发件人: sashiko-bot@kernel.org
17. **[12-16 16:45]** Re: [PATCH v8 11/12] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: sashiko-bot@kernel.org
18. **[12-16 16:48]** Re: [PATCH v8 12/12] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: sashiko-bot@kernel.org
19. **[12-16 22:07]** Re: [PATCH v8 01/12] KVM: arm64: Reject stage-2 access flag faults
 for protected VMs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
20. **[12-16 23:02]** Re: [PATCH v8 07/12] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
21. **[12-17 14:17]** Re: [PATCH v8 00/12] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
22. **[12-17 14:36]** Re: [PATCH v8 01/12] KVM: arm64: Reject stage-2 access flag faults
 for protected VMs
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
23. **[12-17 10:14]** Re: [PATCH v8 05/12] KVM: arm64: CCA: Add basic infrastructure for
 creating a realm
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
24. **[12-17 10:40]** Re: [PATCH v8 05/12] KVM: arm64: CCA: Add basic infrastructure for
 creating a realm
   - 发件人: Steven Price <steven.price@arm.com>
25. **[12-17 10:50]** Re: [PATCH v8 00/12] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
26. **[12-17 11:11]** Re: [PATCH v8 07/12] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
27. **[12-17 14:00]** Re: [PATCH v8 06/12] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
28. **[12-17 15:54]** Re: [PATCH v8 11/12] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Steven Price <steven.price@arm.com>
29. **[12-17 16:16]** Re: [PATCH v8 07/12] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
30. **[12-17 16:44]** Re: [PATCH v8 12/12] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: Steven Price <steven.price@arm.com>
31. **[12-17 22:55]** Re: [PATCH v8 07/12] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
32. **[12-18 16:55]** Re: [PATCH v8 11/12] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
33. **[12-18 17:18]** Re: [PATCH v8 12/12] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>

---

### Thread 4: [PATCH v4 00/18] KVM: arm64: selftests: Tests for protected VMs

**📧 邮件数**: 27 | **👥 参与者**: 2 | **📅 开始时间**: Mon, 14 Dec 2026 09:36:06 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:27, 40893 tokens)

#### 📝 邮件列表

1. **[12-14 09:36]** [PATCH v4 00/18] KVM: arm64: selftests: Tests for protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[12-14 09:36]** [PATCH v4 01/18] KVM: arm64: selftests: Inject an abort before a vCPU's first run
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
3. **[12-14 09:36]** [PATCH v4 02/18] KVM: selftests: Allow arm64 tests to create protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
4. **[12-14 09:36]** [PATCH v4 03/18] tools: arm-smccc: Add the pKVM memory sharing function IDs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
5. **[12-14 09:36]** [PATCH v4 04/18] KVM: selftests: Record the ucall pool's guest physical address
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
6. **[12-14 09:36]** [PATCH v4 05/18] KVM: arm64: selftests: Add protected-VM boot trampoline
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
7. **[12-14 09:36]** [PATCH v4 06/18] KVM: arm64: selftests: Add protected-VM library helpers
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
8. **[12-14 09:36]** [PATCH v4 07/18] KVM: arm64: selftests: Add pkvm_host_abi host-interface test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
9. **[12-14 09:36]** [PATCH v4 08/18] KVM: arm64: selftests: Add pkvm_psci multi-vCPU PSCI test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
10. **[12-14 09:36]** [PATCH v4 09/18] KVM: arm64: selftests: Add pkvm_mem_share hypercall test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
11. **[12-14 09:36]** [PATCH v4 10/18] KVM: arm64: selftests: Add pkvm_smccc hypercall test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
12. **[12-14 09:36]** [PATCH v4 11/18] KVM: arm64: selftests: Add pkvm_id_regs register and trap test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
13. **[12-14 09:36]** [PATCH v4 12/18] KVM: arm64: selftests: Add pkvm_vcpu_regs register-state test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
14. **[12-14 09:36]** [PATCH v4 13/18] KVM: arm64: selftests: Add pkvm_irq interrupt test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
15. **[12-14 09:36]** [PATCH v4 14/18] KVM: arm64: selftests: Add pkvm_isolation host-access test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
16. **[12-14 09:36]** [PATCH v4 15/18] KVM: arm64: selftests: Add pkvm_lifecycle teardown test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
17. **[12-14 09:36]** [PATCH v4 16/18] KVM: arm64: selftests: Add pkvm_exceptions debug and SError test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
18. **[12-14 09:36]** [PATCH v4 17/18] KVM: arm64: selftests: Add pkvm_sve vector-length test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
19. **[12-14 09:36]** [PATCH v4 18/18] KVM: arm64: selftests: Check MOPS, PIE, POE and FPMR in a protected VM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
20. **[12-14 09:48]** Re: [PATCH v4 02/18] KVM: selftests: Allow arm64 tests to create
 protected VMs
   - 发件人: sashiko-bot@kernel.org
21. **[12-14 09:54]** Re: [PATCH v4 15/18] KVM: arm64: selftests: Add pkvm_lifecycle
 teardown test
   - 发件人: sashiko-bot@kernel.org
22. **[12-14 09:54]** Re: [PATCH v4 14/18] KVM: arm64: selftests: Add pkvm_isolation
 host-access test
   - 发件人: sashiko-bot@kernel.org
23. **[12-14 09:55]** Re: [PATCH v4 02/18] KVM: selftests: Allow arm64 tests to create
 protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
24. **[12-14 09:57]** Re: [PATCH v4 16/18] KVM: arm64: selftests: Add pkvm_exceptions
 debug and SError test
   - 发件人: sashiko-bot@kernel.org
25. **[12-14 10:00]** Re: [PATCH v4 14/18] KVM: arm64: selftests: Add pkvm_isolation
 host-access test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
26. **[12-14 10:21]** Re: [PATCH v4 15/18] KVM: arm64: selftests: Add pkvm_lifecycle
 teardown test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
27. **[12-14 10:26]** Re: [PATCH v4 16/18] KVM: arm64: selftests: Add pkvm_exceptions debug
 and SError test
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 5: [PATCH v11 00/23] coco: guest: Add a shared-granule allocator for host-shared memory

**📧 邮件数**: 24 | **👥 参与者**: 4 | **📅 开始时间**: Wed,  2 Dec 2026 15:24:23 +0530

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:11 新:13, 8468 tokens)

#### 📝 邮件列表

1. **[12-02 15:24]** [PATCH v11 00/23] coco: guest: Add a shared-granule allocator for host-shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
2. **[12-02 15:24]** [PATCH v11 07/23] x86/mm: Clear memory after successful decryption transitions
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
3. **[12-02 15:24]** [PATCH v11 16/23] dma-pool: Align shared atomic pools to the CoCo sharing granule
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
4. **[12-02 15:24]** [PATCH v11 23/23] swiotlb: Make rounded shared pool capacity allocatable
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
5. **[12-08 22:49]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
6. **[12-09 12:58]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
7. **[12-09 08:03]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
8. **[12-13 11:33]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
9. **[12-12 22:40]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
10. **[12-13 17:06]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
11. **[12-13 14:13]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
12. **[12-14 09:28]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
13. **[12-13 22:11]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
14. **[12-14 11:49]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
15. **[12-14 11:57]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
16. **[12-15 21:43]** Re: [PATCH v11 07/23] x86/mm: Clear memory after successful
 decryption transitions
   - 发件人: Borislav Petkov <bp@alien8.de>
17. **[12-16 16:36]** Re: [PATCH v11 16/23] dma-pool: Align shared atomic pools to the CoCo
 sharing granule
   - 发件人: Alexey Kardashevskiy <aik@amd.com>
18. **[12-16 11:44]** Re: [PATCH v11 16/23] dma-pool: Align shared atomic pools to the
 CoCo sharing granule
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
19. **[12-16 17:23]** Re: [PATCH v11 23/23] swiotlb: Make rounded shared pool capacity
 allocatable
   - 发件人: Alexey Kardashevskiy <aik@amd.com>
20. **[12-16 12:47]** Re: [PATCH v11 16/23] dma-pool: Align shared atomic pools to the
 CoCo sharing granule
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
21. **[12-16 13:05]** Re: [PATCH v11 23/23] swiotlb: Make rounded shared pool capacity
 allocatable
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
22. **[12-16 23:02]** Re: [PATCH v11 16/23] dma-pool: Align shared atomic pools to the CoCo
 sharing granule
   - 发件人: Alexey Kardashevskiy <aik@amd.com>
23. **[12-17 12:28]** Re: [PATCH v11 16/23] dma-pool: Align shared atomic pools to the CoCo
 sharing granule
   - 发件人: Alexey Kardashevskiy <aik@amd.com>
24. **[12-17 12:37]** Re: [PATCH v11 16/23] dma-pool: Align shared atomic pools to the
 CoCo sharing granule
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>

---

### Thread 6: [PATCH 0/8] KVM: arm64: vgic: Rework WFI entry/exit (and a bit more)

**📧 邮件数**: 21 | **👥 参与者**: 4 | **📅 开始时间**: Fri, 18 Dec 2026 14:54:46 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:21, 12057 tokens)

#### 📝 邮件列表

1. **[12-18 14:54]** [PATCH 0/8] KVM: arm64: vgic: Rework WFI entry/exit (and a bit more)
   - 发件人: Marc Zyngier <maz@kernel.org>
2. **[12-18 14:54]** [PATCH 1/8] KVM: arm64: Move timer PPI unmasking to GICv3 load on GICv5 hosts
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-18 14:54]** [PATCH 2/8] KVM: arm64: Disentangle vgic_{put,load}()'s handling of WFI
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-18 14:54]** [PATCH 3/8] KVM: arm64: vgic-v4: Drop custom tracking of residency
   - 发件人: Marc Zyngier <maz@kernel.org>
5. **[12-18 14:54]** [PATCH 4/8] KVM: arm64: vgic: use a common KVM_REQ_RELOAD_GIC request
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-18 14:54]** [PATCH 5/8] KVM: arm64: vgic-v5: Drop the vPE resident shadow state
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[12-18 14:54]** [PATCH 6/8] KVM: arm64: Use KVM_REQ_UNBLOCK as WFI exit method
   - 发件人: Marc Zyngier <maz@kernel.org>
8. **[12-18 14:54]** [PATCH 7/8] KVM: arm64: vgic-v5: Unblock WFI when enabling the IRS
   - 发件人: Marc Zyngier <maz@kernel.org>
9. **[12-18 14:54]** [PATCH 8/8] KVM: arm64: vgic-v3: Unblock WFI when enabling the distributor
   - 发件人: Marc Zyngier <maz@kernel.org>
10. **[12-18 15:04]** Re: [PATCH 2/8] KVM: arm64: Disentangle vgic_{put,load}()'s
 handling of WFI
   - 发件人: sashiko-bot@kernel.org
11. **[12-18 15:05]** Re: [PATCH 5/8] KVM: arm64: vgic-v5: Drop the vPE resident shadow
 state
   - 发件人: sashiko-bot@kernel.org
12. **[12-18 15:05]** Re: [PATCH 4/8] KVM: arm64: vgic: use a common KVM_REQ_RELOAD_GIC
 request
   - 发件人: sashiko-bot@kernel.org
13. **[12-18 15:05]** Re: [PATCH 7/8] KVM: arm64: vgic-v5: Unblock WFI when enabling the
 IRS
   - 发件人: sashiko-bot@kernel.org
14. **[12-18 15:10]** Re: [PATCH 6/8] KVM: arm64: Use KVM_REQ_UNBLOCK as WFI exit method
   - 发件人: sashiko-bot@kernel.org
15. **[12-18 15:13]** Re: [PATCH 3/8] KVM: arm64: vgic-v4: Drop custom tracking of
 residency
   - 发件人: sashiko-bot@kernel.org
16. **[12-18 15:18]** Re: [PATCH 8/8] KVM: arm64: vgic-v3: Unblock WFI when enabling the
 distributor
   - 发件人: sashiko-bot@kernel.org
17. **[12-18 10:57]** Re: [PATCH 3/8] KVM: arm64: vgic-v4: Drop custom tracking of
 residency
   - 发件人: Oliver Upton <oupton@kernel.org>
18. **[12-19 04:01]** Re: [PATCH 0/8] KVM: arm64: vgic: Rework WFI entry/exit (and a bit more)
   - 发件人: Jia He <justin.he@arm.com>
19. **[12-19 10:31]** Re: [PATCH 3/8] KVM: arm64: vgic-v4: Drop custom tracking of residency
   - 发件人: Marc Zyngier <maz@kernel.org>
20. **[12-19 11:15]** Re: [PATCH 6/8] KVM: arm64: Use KVM_REQ_UNBLOCK as WFI exit method
   - 发件人: Marc Zyngier <maz@kernel.org>
21. **[12-19 12:06]** Re: [PATCH 0/8] KVM: arm64: vgic: Rework WFI entry/exit (and a bit more)
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 7: [PATCH 00/11] KVM: arm64: Pile of fixes for the vPMU

**📧 邮件数**: 21 | **👥 参与者**: 3 | **📅 开始时间**: Fri, 18 Dec 2026 00:44:00 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:21, 7589 tokens)

#### 📝 邮件列表

1. **[12-18 00:44]** [PATCH 00/11] KVM: arm64: Pile of fixes for the vPMU
   - 发件人: Oliver Upton <oupton@kernel.org>
2. **[12-18 00:44]** [PATCH 01/11] KVM: arm64: Freeze counter count after first run
   - 发件人: Oliver Upton <oupton@kernel.org>
3. **[12-18 00:44]** [PATCH 02/11] KVM: arm64: Mask EL2-reserved bits on guest bitmap reads
   - 发件人: Oliver Upton <oupton@kernel.org>
4. **[12-18 00:44]** [PATCH 03/11] KVM: arm64: Keep implemented counter mask EL-independent
   - 发件人: Oliver Upton <oupton@kernel.org>
5. **[12-18 00:44]** [PATCH 04/11] KVM: arm64: PMU: Preserve EL2 bitmap state during migration
   - 发件人: Oliver Upton <oupton@kernel.org>
6. **[12-18 00:44]** [PATCH 05/11] KVM: arm64: nv: Fix cycle counter filtering at EL2
   - 发件人: Oliver Upton <oupton@kernel.org>
7. **[12-18 00:44]** [PATCH 06/11] KVM: arm64: nv: Respect MDCR_EL2.HPME in kvm_pmu_counter_increment()
   - 发件人: Oliver Upton <oupton@kernel.org>
8. **[12-18 00:44]** [PATCH 07/11] KVM: arm64: Invalidate the backing perf event for PMCR_EL0.DP change
   - 发件人: Oliver Upton <oupton@kernel.org>
9. **[12-18 00:44]** [PATCH 08/11] KVM: arm64: Invalidate perf events for PMCR_EL0.LP change
   - 发件人: Oliver Upton <oupton@kernel.org>
10. **[12-18 00:44]** [PATCH 09/11] KVM: arm64: nv: Invalidate perf events for PMU fields in MDCR_EL2
   - 发件人: Oliver Upton <oupton@kernel.org>
11. **[12-18 00:44]** [PATCH 10/11] KVM: arm64: nv: Invalidate perf events on nested transitions
   - 发件人: Oliver Upton <oupton@kernel.org>
12. **[12-18 00:44]** [PATCH 11/11] KVM: arm64: Respect EL filters when manually incrementing counter
   - 发件人: Oliver Upton <oupton@kernel.org>
13. **[12-18 09:00]** Re: [PATCH 02/11] KVM: arm64: Mask EL2-reserved bits on guest
 bitmap reads
   - 发件人: sashiko-bot@kernel.org
14. **[12-18 09:05]** Re: [PATCH 10/11] KVM: arm64: nv: Invalidate perf events on nested
 transitions
   - 发件人: sashiko-bot@kernel.org
15. **[12-18 09:07]** Re: [PATCH 09/11] KVM: arm64: nv: Invalidate perf events for PMU
 fields in MDCR_EL2
   - 发件人: sashiko-bot@kernel.org
16. **[12-18 01:38]** Re: [PATCH 09/11] KVM: arm64: nv: Invalidate perf events for PMU
 fields in MDCR_EL2
   - 发件人: Oliver Upton <oupton@kernel.org>
17. **[12-18 09:42]** Re: [PATCH 01/11] KVM: arm64: Freeze counter count after first run
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
18. **[12-18 01:44]** Re: [PATCH 10/11] KVM: arm64: nv: Invalidate perf events on nested
 transitions
   - 发件人: Oliver Upton <oupton@kernel.org>
19. **[12-18 09:54]** Re: [PATCH 02/11] KVM: arm64: Mask EL2-reserved bits on guest bitmap
 reads
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
20. **[12-18 10:10]** Re: [PATCH 03/11] KVM: arm64: Keep implemented counter mask
 EL-independent
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
21. **[12-18 11:32]** Re: [PATCH 04/11] KVM: arm64: PMU: Preserve EL2 bitmap state during
 migration
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>

---

### Thread 8: [PATCH v3 0/3] KVM: arm64: Fix GICv5 timer lockdep and WFI doorbell handling

**📧 邮件数**: 15 | **👥 参与者**: 4 | **📅 开始时间**: Sun, 13 Dec 2026 10:00:40 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:5 新:10, 5875 tokens)

#### 📝 邮件列表

1. **[12-13 10:00]** [PATCH v3 0/3] KVM: arm64: Fix GICv5 timer lockdep and WFI doorbell handling
   - 发件人: Jia He <justin.he@arm.com>
2. **[12-13 10:00]** [PATCH v3 1/3] KVM: arm64: Give the host timer interrupts a separate lockdep class
   - 发件人: Jia He <justin.he@arm.com>
3. **[12-13 10:00]** [PATCH v3 2/3] KVM: arm64: gic-v5: Leave WFI on an IRS reload request
   - 发件人: Jia He <justin.he@arm.com>
4. **[12-13 15:37]** Re: [PATCH v3 1/3] KVM: arm64: Give the host timer interrupts a separate lockdep class
   - 发件人: Marc Zyngier <maz@kernel.org>
5. **[12-13 15:41]** Re: [PATCH v3 2/3] KVM: arm64: gic-v5: Leave WFI on an IRS reload request
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-14 03:20]** RE: [PATCH v3 1/3] KVM: arm64: Give the host timer interrupts a
 separate lockdep class
   - 发件人: Justin He <Justin.He@arm.com>
7. **[12-14 04:15]** RE: [PATCH v3 2/3] KVM: arm64: gic-v5: Leave WFI on an IRS reload
 request
   - 发件人: Justin He <Justin.He@arm.com>
8. **[12-14 19:17]** Re: [PATCH v3 1/3] KVM: arm64: Give the host timer interrupts a separate lockdep class
   - 发件人: Marc Zyngier <maz@kernel.org>
9. **[12-14 19:24]** Re: [PATCH v3 2/3] KVM: arm64: gic-v5: Leave WFI on an IRS reload request
   - 发件人: Marc Zyngier <maz@kernel.org>
10. **[12-15 06:02]** RE: [PATCH v3 1/3] KVM: arm64: Give the host timer interrupts a
 separate lockdep class
   - 发件人: Justin He <Justin.He@arm.com>
11. **[12-15 09:42]** RE: [PATCH v3 2/3] KVM: arm64: gic-v5: Leave WFI on an IRS reload
 request
   - 发件人: Justin He <Justin.He@arm.com>
12. **[12-15 12:48]** Re: [PATCH v3 1/3] KVM: arm64: Give the host timer interrupts a separate lockdep class
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
13. **[12-15 14:15]** RE: [PATCH v3 1/3] KVM: arm64: Give the host timer interrupts a
 separate lockdep class
   - 发件人: Justin He <Justin.He@arm.com>
14. **[12-15 17:08]** Re: [PATCH v3 2/3] KVM: arm64: gic-v5: Leave WFI on an IRS reload request
   - 发件人: Marc Zyngier <maz@kernel.org>
15. **[12-16 07:28]** RE: [PATCH v3 2/3] KVM: arm64: gic-v5: Leave WFI on an IRS reload
 request
   - 发件人: Justin He <Justin.He@arm.com>

---

### Thread 9: [PATCH v2 00/10] KVM: arm64: Fix VGICv5 IRS setup and irqfd
 capability reporting

**📧 邮件数**: 13 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 18 Dec 2026 15:36:50 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:13, 17174 tokens)

#### 📝 邮件列表

1. **[12-18 15:36]** [PATCH v2 00/10] KVM: arm64: Fix VGICv5 IRS setup and irqfd
 capability reporting
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
2. **[12-18 15:36]** [PATCH v2 01/10] KVM: arm64: gic-v5: Add a shared PA range helper
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
3. **[12-18 15:36]** [PATCH v2 02/10] KVM: arm64: gic-v5: Derive IRS PA range from
 KVM's address limit
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
4. **[12-18 15:36]** [PATCH v2 03/10] KVM: selftests: Check VGICv5 IRS PA range
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
5. **[12-18 15:36]** [PATCH v2 04/10] KVM: arm64: gic-v5: Simplify SPI selection for
 the single virtual IRS
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
6. **[12-18 15:36]** [PATCH v2 05/10] KVM: arm64: gic-v5: Simplify validation of the
 guest IST format
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
7. **[12-18 15:36]** [PATCH v2 06/10] KVM: arm64: gic-v5: Add a helper for RAZ/WI IRS
 registers
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
8. **[12-18 15:36]** [PATCH v2 07/10] KVM: arm64: gic-v5: Store encoded IRS register
 values
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
9. **[12-18 15:36]** [PATCH v2 08/10] KVM: arm64: gic-v5: Gate VPE selection control on
 virtual 1ofN
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
10. **[12-18 15:36]** [PATCH v2 09/10] KVM: arm64: vgic-v5: Report irqfd resampling as
 unsupported
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
11. **[12-18 15:37]** [PATCH v2 10/10] KVM: selftests: Check irqfd resampling capability
 on VGICv5
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
12. **[12-18 15:57]** Re: [PATCH v2 09/10] KVM: arm64: vgic-v5: Report irqfd resampling
 as unsupported
   - 发件人: sashiko-bot@kernel.org
13. **[12-18 16:47]** Re: [PATCH v2 09/10] KVM: arm64: vgic-v5: Report irqfd resampling as
 unsupported
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>

---

### Thread 10: [PATCH 00/10] KVM: arm64: Fix VGICv5 IRS setup and irqfd
 capability reporting

**📧 邮件数**: 13 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 17 Dec 2026 11:38:27 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:13, 16739 tokens)

#### 📝 邮件列表

1. **[12-17 11:38]** [PATCH 00/10] KVM: arm64: Fix VGICv5 IRS setup and irqfd
 capability reporting
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
2. **[12-17 11:38]** [PATCH 01/10] KVM: arm64: gic-v5: Add a shared PA range helper
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
3. **[12-17 11:38]** [PATCH 02/10] KVM: arm64: gic-v5: Derive IRS PA range from KVM's
 address limit
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
4. **[12-17 11:38]** [PATCH 03/10] KVM: selftests: Check VGICv5 IRS PA range
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
5. **[12-17 11:38]** [PATCH 04/10] KVM: arm64: gic-v5: Simplify SPI selection for the
 single virtual IRS
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
6. **[12-17 11:38]** [PATCH 05/10] KVM: arm64: gic-v5: Simplify validation of the guest
 IST format
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
7. **[12-17 11:38]** [PATCH 06/10] KVM: arm64: gic-v5: Add a helper for RAZ/WI IRS
 registers
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
8. **[12-17 11:38]** [PATCH 07/10] KVM: arm64: gic-v5: Store encoded IRS register
 values
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
9. **[12-17 11:38]** [PATCH 08/10] KVM: arm64: gic-v5: Gate VPE selection control on
 virtual 1ofN
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
10. **[12-17 11:38]** [PATCH 09/10] KVM: arm64: vgic-v5: Report irqfd resampling as
 unsupported
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
11. **[12-17 11:38]** [PATCH 10/10] KVM: selftests: Check irqfd resampling capability on
 VGICv5
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>
12. **[12-17 11:52]** Re: [PATCH 09/10] KVM: arm64: vgic-v5: Report irqfd resampling as
 unsupported
   - 发件人: sashiko-bot@kernel.org
13. **[12-18 14:50]** Re: [PATCH 09/10] KVM: arm64: vgic-v5: Report irqfd resampling as
 unsupported
   - 发件人: Sascha Bischoff <sascha.bischoff@arm.com>

---

### Thread 11: [PATCH v2 0/4] KVM: arm64: Fixes for a vCPU caught in a disallowed AArch32 mode

**📧 邮件数**: 11 | **👥 参与者**: 4 | **📅 开始时间**: Tue,  8 Dec 2026 08:46:14 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:10, 3592 tokens)

#### 📝 邮件列表

1. **[12-08 08:46]** [PATCH v2 0/4] KVM: arm64: Fixes for a vCPU caught in a disallowed AArch32 mode
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[12-16 13:01]** [PATCH v2 0/4] KVM: arm64: vgic-v2: Don't emulate GICV accesses
 for a VM without a vgic
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[12-16 13:01]** [PATCH v2 1/4] KVM: arm64: vgic: Set the GIC addresses to
 VGIC_ADDR_UNDEF at VM creation
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[12-16 13:01]** [PATCH v2 2/4] KVM: arm64: vgic-v2: Check VGIC model in
 __vgic_v2_perform_cpuif_access()
   - 发件人: Dan Carpenter <dan@pereq.eu>
5. **[12-16 13:01]** [PATCH v2 3/4] KVM: arm64: vgic-v2: Fix __is_be() for EL0 accesses
   - 发件人: Dan Carpenter <dan@pereq.eu>
6. **[12-16 13:01]** [PATCH v2 4/4] KVM: arm64: vgic-v2: Sign extend GICV reads done
 with LDRSW
   - 发件人: Dan Carpenter <dan@pereq.eu>
7. **[12-16 10:09]** Re: [PATCH v2 3/4] KVM: arm64: vgic-v2: Fix __is_be() for EL0
 accesses
   - 发件人: sashiko-bot@kernel.org
8. **[12-16 10:09]** Re: [PATCH v2 2/4] KVM: arm64: vgic-v2: Check VGIC model in
 __vgic_v2_perform_cpuif_access()
   - 发件人: sashiko-bot@kernel.org
9. **[12-16 14:23]** Re: [PATCH v2 2/4] KVM: arm64: vgic-v2: Check VGIC model in
 __vgic_v2_perform_cpuif_access()
   - 发件人: Dan Carpenter <dan@pereq.eu>
10. **[12-16 14:31]** Re: [PATCH v2 3/4] KVM: arm64: vgic-v2: Fix __is_be() for EL0
 accesses
   - 发件人: Dan Carpenter <dan@pereq.eu>
11. **[12-16 10:55]** Re: [PATCH v2 0/4] KVM: arm64: Fixes for a vCPU caught in a disallowed AArch32 mode
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 12: [PATCH 0/2] KVM: arm64: nv: Fix a race in stage-2 TLBIs

**📧 邮件数**: 11 | **👥 参与者**: 3 | **📅 开始时间**: Tue, 15 Dec 2026 15:00:13 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:11, 9194 tokens)

#### 📝 邮件列表

1. **[12-15 15:00]** [PATCH 0/2] KVM: arm64: nv: Fix a race in stage-2 TLBIs
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-15 15:00]** [PATCH 1/2] KVM: arm64: nv: Make a shadow stage-2 fault retry
 after a stage-2 TLBI
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[12-15 15:00]** [PATCH 2/2] KVM: arm64: selftests: Race a stage-2 TLBI with a
 shadow stage-2 fault
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[12-15 12:15]** Re: [PATCH 2/2] KVM: arm64: selftests: Race a stage-2 TLBI with a
 shadow stage-2 fault
   - 发件人: sashiko-bot@kernel.org
5. **[12-15 12:16]** Re: [PATCH 1/2] KVM: arm64: nv: Make a shadow stage-2 fault retry
 after a stage-2 TLBI
   - 发件人: sashiko-bot@kernel.org
6. **[12-15 17:20]** Re: [PATCH 1/2] KVM: arm64: nv: Make a shadow stage-2 fault retry
 after a stage-2 TLBI
   - 发件人: Dan Carpenter <dan@pereq.eu>
7. **[12-15 17:28]** [PATCH 0/2] KVM: arm64: vgic-its: Fix ITS base address after a
 failed registration
   - 发件人: Raffaele Tranfaglia via B4 Relay <devnull+raffaele.tranfaglia.gmail.com@kernel.org>
8. **[12-15 17:28]** [PATCH 1/2] KVM: arm64: vgic-its: Clear the ITS base address if
 registration fails
   - 发件人: Raffaele Tranfaglia via B4 Relay <devnull+raffaele.tranfaglia.gmail.com@kernel.org>
9. **[12-15 17:28]** [PATCH 2/2] KVM: arm64: selftests: Test ITS base address retry
 after a full MMIO bus
   - 发件人: Raffaele Tranfaglia via B4 Relay <devnull+raffaele.tranfaglia.gmail.com@kernel.org>
10. **[12-15 16:38]** Re: [PATCH 1/2] KVM: arm64: vgic-its: Clear the ITS base address if
 registration fails
   - 发件人: sashiko-bot@kernel.org
11. **[12-15 16:38]** Re: [PATCH 2/2] KVM: arm64: selftests: Test ITS base address retry
 after a full MMIO bus
   - 发件人: sashiko-bot@kernel.org

---

### Thread 13: [PATCH v3 0/2] KVM: arm64: Don't load hardware vCPU state before first run

**📧 邮件数**: 9 | **👥 参与者**: 5 | **📅 开始时间**: Sun,  6 Dec 2026 03:11:03 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:6 新:3, 1682 tokens)

#### 📝 邮件列表

1. **[12-06 03:11]** [PATCH v3 0/2] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Jia He <justin.he@arm.com>
2. **[12-06 03:11]** [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Jia He <justin.he@arm.com>
3. **[12-06 23:54]** Re: [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
4. **[12-07 01:07]** RE: [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Justin He <Justin.He@arm.com>
5. **[12-07 08:20]** Re: [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-07 09:57]** RE: [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Justin He <Justin.He@arm.com>
7. **[12-14 16:41]** Re: [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
8. **[12-14 17:05]** Re: [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Marc Zyngier <maz@kernel.org>
9. **[12-14 17:18]** Re: [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>

---

### Thread 14: [PATCH 0/5] KVM: arm64: vgic: Fix some minor vgic initialization
 bugs

**📧 邮件数**: 8 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 18 Dec 2026 14:21:02 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:8, 2856 tokens)

#### 📝 邮件列表

1. **[12-18 14:21]** [PATCH 0/5] KVM: arm64: vgic: Fix some minor vgic initialization
 bugs
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-18 14:21]** [PATCH 1/5] KVM: arm64: vgic-its: Reset ->vgic_its_base on error
 path
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[12-18 14:21]** [PATCH 2/5] KVM: arm64: vgic: Don't lower max_vcpus when
 kvm_vgic_create() fails
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[12-18 14:21]** [PATCH 3/5] KVM: arm64: vgic-v3: Reject REDIST_REGION after a
 legacy REDIST address
   - 发件人: Dan Carpenter <dan@pereq.eu>
5. **[12-18 14:21]** [PATCH 4/5] KVM: arm64: selftests: Update the mixed REDIST_REGION
 and REDIST test
   - 发件人: Dan Carpenter <dan@pereq.eu>
6. **[12-18 14:21]** [PATCH 5/5] KVM: arm64: vgic-v5: Read the VM id after the init
 check when saving ISTs
   - 发件人: Dan Carpenter <dan@pereq.eu>
7. **[12-18 11:31]** Re: [PATCH 1/5] KVM: arm64: vgic-its: Reset ->vgic_its_base on
 error path
   - 发件人: sashiko-bot@kernel.org
8. **[12-18 14:49]** Re: [PATCH 1/5] KVM: arm64: vgic-its: Reset ->vgic_its_base on error
 path
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 15: [PATCH v4 0/2] KVM: arm64: nv: Fix stale and duplicate guest S2
 tracking entries

**📧 邮件数**: 7 | **👥 参与者**: 4 | **📅 开始时间**: Tue,  8 Dec 2026 23:03:51 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:5 新:2, 1066 tokens)

#### 📝 邮件列表

1. **[12-08 23:03]** [PATCH v4 0/2] KVM: arm64: nv: Fix stale and duplicate guest S2
 tracking entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
2. **[12-08 23:03]** [PATCH v4 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2 mapping entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
3. **[12-08 23:23]** Re: [PATCH v4 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2
 mapping entries
   - 发件人: sashiko-bot@kernel.org
4. **[12-09 17:48]** Re: [PATCH v4 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2
 mapping entries
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
5. **[12-09 23:53]** Re: [PATCH v4 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2
 mapping entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
6. **[12-15 08:27]** Re: [PATCH v4 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2 mapping entries
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[12-15 20:53]** Re: [PATCH v4 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2
 mapping entries
   - 发件人: Colton Lewis <coltonlewis@google.com>

---

### Thread 16: [PATCH 0/3] KVM: arm64: selftests: Add a couple selftests

**📧 邮件数**: 6 | **👥 参与者**: 2 | **📅 开始时间**: Wed, 16 Dec 2026 10:13:09 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:6, 14851 tokens)

#### 📝 邮件列表

1. **[12-16 10:13]** [PATCH 0/3] KVM: arm64: selftests: Add a couple selftests
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-16 10:13]** [PATCH 1/3] KVM: arm64: nv: Make non-shareable range TLBIs UNDEF
 if not advertised
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[12-16 10:13]** [PATCH 2/3] KVM: arm64: selftests: Test the stage-2 TLBIs by IPA
 of a guest hypervisor
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[12-16 10:13]** [PATCH 3/3] KVM: arm64: selftests: Test exceptions injected with
 KVM_SET_VCPU_EVENTS
   - 发件人: Dan Carpenter <dan@pereq.eu>
5. **[12-16 07:25]** Re: [PATCH 3/3] KVM: arm64: selftests: Test exceptions injected
 with KVM_SET_VCPU_EVENTS
   - 发件人: sashiko-bot@kernel.org
6. **[12-16 07:29]** Re: [PATCH 2/3] KVM: arm64: selftests: Test the stage-2 TLBIs by
 IPA of a guest hypervisor
   - 发件人: sashiko-bot@kernel.org

---

### Thread 17: [PATCH] KVM: arm64: Retry a long-term pin of a protected guest page on -ENOMEM

**📧 邮件数**: 6 | **👥 参与者**: 3 | **📅 开始时间**: Wed,  9 Dec 2026 08:26:12 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:3 新:3, 885 tokens)

#### 📝 邮件列表

1. **[12-09 08:26]** [PATCH] KVM: arm64: Retry a long-term pin of a protected guest page on -ENOMEM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[12-10 09:09]** Re: [PATCH] KVM: arm64: Retry a long-term pin of a protected guest
 page on -ENOMEM
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
3. **[12-11 22:24]** Re: [PATCH] KVM: arm64: Retry a long-term pin of a protected guest
 page on -ENOMEM
   - 发件人: Will Deacon <will@kernel.org>
4. **[12-14 07:54]** Re: [PATCH] KVM: arm64: Retry a long-term pin of a protected guest
 page on -ENOMEM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
5. **[12-14 09:30]** Re: [PATCH] KVM: arm64: Retry a long-term pin of a protected guest
 page on -ENOMEM
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
6. **[12-14 16:06]** Re: [PATCH] KVM: arm64: Retry a long-term pin of a protected guest
 page on -ENOMEM
   - 发件人: Will Deacon <will@kernel.org>

---

### Thread 18: [PATCH 0/1] firmware: arm_rmm: Delay RMM activation

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Thu,  3 Dec 2026 19:04:59 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:4 新:1, 1089 tokens)

#### 📝 邮件列表

1. **[12-03 19:04]** [PATCH 0/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
2. **[12-03 19:05]** [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
3. **[12-03 19:23]** Re: [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: sashiko-bot@kernel.org
4. **[12-03 22:51]** Re: [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
5. **[12-18 18:14]** Re: [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>

---

### Thread 19: [PATCH v5 0/3] KVM: arm64: Require RAS support and fix guest
 RAS/MTE state

**📧 邮件数**: 5 | **👥 参与者**: 2 | **📅 开始时间**: Mon, 14 Dec 2026 17:22:35 +0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:5, 2680 tokens)

#### 📝 邮件列表

1. **[12-14 17:22]** [PATCH v5 0/3] KVM: arm64: Require RAS support and fix guest
 RAS/MTE state
   - 发件人: Minhang Zhang via B4 Relay <devnull+sesame_h.qq.com@kernel.org>
2. **[12-14 17:22]** [PATCH v5 1/3] KVM: arm64: Mandate CONFIG_ARM64_RAS_EXTN for KVM
 support
   - 发件人: Minhang Zhang via B4 Relay <devnull+sesame_h.qq.com@kernel.org>
3. **[12-14 17:22]** [PATCH v5 2/3] KVM: arm64: Clear the guest's view of DISR_EL1 when
 RAS is hidden
   - 发件人: Minhang Zhang via B4 Relay <devnull+sesame_h.qq.com@kernel.org>
4. **[12-14 17:22]** [PATCH v5 3/3] KVM: arm64: Only clamp MTE_frac when the VM has MTE
   - 发件人: Minhang Zhang via B4 Relay <devnull+sesame_h.qq.com@kernel.org>
5. **[12-16 10:55]** Re: [PATCH v5 0/3] KVM: arm64: Require RAS support and fix guest RAS/MTE state
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 20: [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache on
 user fault

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 03 Dec 2026 18:45:24 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:4, 651 tokens)

#### 📝 邮件列表

1. **[12-03 18:45]** [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache on
 user fault
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
2. **[12-14 14:39]** Re: [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache
 on user fault
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
3. **[12-14 20:18]** Re: [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache on user fault
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-15 10:51]** Re: [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache
 on user fault
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
5. **[12-16 10:55]** Re: [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache on user fault
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 21: [PATCH v2] KVM: arm64: Retry a protected guest's fault when a pin returns -ENOMEM

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Tue, 15 Dec 2026 09:11:56 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:5, 1464 tokens)

#### 📝 邮件列表

1. **[12-15 09:11]** [PATCH v2] KVM: arm64: Retry a protected guest's fault when a pin returns -ENOMEM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[12-15 09:20]** Re: [PATCH v2] KVM: arm64: Retry a protected guest's fault when a
 pin returns -ENOMEM
   - 发件人: sashiko-bot@kernel.org
3. **[12-15 09:44]** Re: [PATCH v2] KVM: arm64: Retry a protected guest's fault when a pin
 returns -ENOMEM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
4. **[12-15 13:28]** Re: [PATCH v2] KVM: arm64: Retry a protected guest's fault when a pin
 returns -ENOMEM
   - 发件人: Quentin Perret <qperret@google.com>
5. **[12-15 13:49]** Re: [PATCH v2] KVM: arm64: Retry a protected guest's fault when a pin returns -ENOMEM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 22: [PATCH v2] KVM: arm64: nv: Sanitize CPTR_EL2

**📧 邮件数**: 4 | **👥 参与者**: 4 | **📅 开始时间**: Fri, 18 Dec 2026 16:16:20 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:4, 2743 tokens)

#### 📝 邮件列表

1. **[12-18 16:16]** [PATCH v2] KVM: arm64: nv: Sanitize CPTR_EL2
   - 发件人: Kajetan Puchalski <kajetan.puchalski@arm.com>
2. **[12-18 16:33]** Re: [PATCH v2] KVM: arm64: nv: Sanitize CPTR_EL2
   - 发件人: sashiko-bot@kernel.org
3. **[12-18 11:35]** Re: [PATCH v2] KVM: arm64: nv: Sanitize CPTR_EL2
   - 发件人: Oliver Upton <oupton@kernel.org>
4. **[12-19 12:42]** Re: [PATCH v2] KVM: arm64: nv: Sanitize CPTR_EL2
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 23: [PATCH v4] KVM: arm64: Size the stage-2 memcaches from the IPA limit

**📧 邮件数**: 4 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 17 Dec 2026 07:25:21 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:4, 2103 tokens)

#### 📝 邮件列表

1. **[12-17 07:25]** [PATCH v4] KVM: arm64: Size the stage-2 memcaches from the IPA limit
   - 发件人: Usama Arif <usama.arif@linux.dev>
2. **[12-17 15:40]** Re: [PATCH v4] KVM: arm64: Size the stage-2 memcaches from the IPA
 limit
   - 发件人: sashiko-bot@kernel.org
3. **[12-17 07:46]** Re: [PATCH v4] KVM: arm64: Size the stage-2 memcaches from the IPA limit
   - 发件人: Usama Arif <usama.arif@linux.dev>
4. **[12-17 16:13]** Re: [PATCH v4] KVM: arm64: Size the stage-2 memcaches from the IPA
 limit
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>

---

### Thread 24: [PATCH] irqchip/gic-v3-its: Work around GIC-700/700T/720AE VMAPP errata

**📧 邮件数**: 4 | **👥 参与者**: 4 | **📅 开始时间**: Tue, 15 Dec 2026 12:47:01 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:4, 1683 tokens)

#### 📝 邮件列表

1. **[12-15 12:47]** [PATCH] irqchip/gic-v3-its: Work around GIC-700/700T/720AE VMAPP errata
   - 发件人: Jia He <justin.he@arm.com>
2. **[12-15 12:54]** Re: [PATCH] irqchip/gic-v3-its: Work around GIC-700/700T/720AE
 VMAPP errata
   - 发件人: sashiko-bot@kernel.org
3. **[12-15 13:16]** Re: [PATCH] irqchip/gic-v3-its: Work around GIC-700/700T/720AE VMAPP errata
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-16 00:36]** Re: [PATCH] irqchip/gic-v3-its: Work around GIC-700/700T/720AE VMAPP
 errata
   - 发件人: Zenghui Yu <zenghui.yu@linux.dev>

---

### Thread 25: [PATCH] KVM: arm64: vgic-v2: Don't emulate GICV accesses for a VM
 without a vgic

**📧 邮件数**: 4 | **👥 参与者**: 3 | **📅 开始时间**: Mon, 14 Dec 2026 18:05:01 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:4, 1221 tokens)

#### 📝 邮件列表

1. **[12-14 18:05]** [PATCH] KVM: arm64: vgic-v2: Don't emulate GICV accesses for a VM
 without a vgic
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-14 17:31]** Re: [PATCH] KVM: arm64: vgic-v2: Don't emulate GICV accesses for a VM without a vgic
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-15 10:43]** Re: [PATCH] KVM: arm64: vgic-v2: Don't emulate GICV accesses for a
 VM without a vgic
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[12-15 07:55]** Re: [PATCH] KVM: arm64: vgic-v2: Don't emulate GICV accesses for a
 VM without a vgic
   - 发件人: sashiko-bot@kernel.org

---

### Thread 26: [PATCH v4 0/9] KVM: arm64: Fix kvm_reset_vcpu() and SError
 handling for nested virt

**📧 邮件数**: 4 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 04 Dec 2026 11:48:04 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:3 新:1, 1063 tokens)

#### 📝 邮件列表

1. **[12-04 11:48]** [PATCH v4 0/9] KVM: arm64: Fix kvm_reset_vcpu() and SError
 handling for nested virt
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-04 11:48]** [PATCH v4 4/9] KVM: arm64: Discard a pending SError when resetting
 a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[12-06 12:00]** Re: [PATCH v4 4/9] KVM: arm64: Discard a pending SError when resetting a vcpu
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-14 11:20]** Re: [PATCH v4 4/9] KVM: arm64: Discard a pending SError when
 resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 27: [PATCH] ubsan: Allow sanitizers to warn when UBSAN_TRAP is enabled

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 18 Dec 2026 10:13:01 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 3437 tokens)

#### 📝 邮件列表

1. **[12-18 10:13]** [PATCH] ubsan: Allow sanitizers to warn when UBSAN_TRAP is enabled
   - 发件人: Kees Cook <kees@kernel.org>
2. **[12-18 17:06]** Re: [PATCH] ubsan: Allow sanitizers to warn when UBSAN_TRAP is
 enabled
   - 发件人: Nathan Chancellor <nathan@kernel.org>
3. **[12-18 20:58]** Re: [PATCH] ubsan: Allow sanitizers to warn when UBSAN_TRAP is
 enabled
   - 发件人: Kees Cook <kees@kernel.org>

---

### Thread 28: [PATCH] KVM: arm64: nv: Sanitize CPTR_EL2

**📧 邮件数**: 3 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 17 Dec 2026 16:46:15 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 1408 tokens)

#### 📝 邮件列表

1. **[12-17 16:46]** [PATCH] KVM: arm64: nv: Sanitize CPTR_EL2
   - 发件人: Kajetan Puchalski <kajetan.puchalski@arm.com>
2. **[12-17 17:05]** Re: [PATCH] KVM: arm64: nv: Sanitize CPTR_EL2
   - 发件人: sashiko-bot@kernel.org
3. **[12-17 17:06]** Re: [PATCH] KVM: arm64: nv: Sanitize CPTR_EL2
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 29: [PATCH] KVM: arm64: Accept a full size pKVM fixblock

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 17 Dec 2026 13:52:37 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 683 tokens)

#### 📝 邮件列表

1. **[12-17 13:52]** [PATCH] KVM: arm64: Accept a full size pKVM fixblock
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-17 13:52]** Re: [PATCH] KVM: arm64: Accept a full size pKVM fixblock
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
3. **[12-17 17:23]** Re: [PATCH] KVM: arm64: Accept a full size pKVM fixblock
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 30: [PATCH v3] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Mon,  7 Dec 2026 06:45:04 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:2, 889 tokens)

#### 📝 邮件列表

1. **[12-07 06:45]** [PATCH v3] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Usama Arif <usama.arif@linux.dev>
2. **[12-14 15:05]** Re: [PATCH v3] KVM: arm64: Size the stage-2 memcache from
 kvm_mmu_cache_min_pages()
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
3. **[12-16 12:34]** Re: [PATCH v3] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Usama Arif <usama.arif@linux.dev>

---

### Thread 31: [PATCH] KVM: arm64: nv: Use FEAT_PAuth2 XOR semantics in kvm_auth_eretax()

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Mon, 14 Dec 2026 23:17:16 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 1106 tokens)

#### 📝 邮件列表

1. **[12-14 23:17]** [PATCH] KVM: arm64: nv: Use FEAT_PAuth2 XOR semantics in kvm_auth_eretax()
   - 发件人: Colton Lewis <coltonlewis@google.com>
2. **[12-15 08:12]** Re: [PATCH] KVM: arm64: nv: Use FEAT_PAuth2 XOR semantics in kvm_auth_eretax()
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-15 20:29]** Re: [PATCH] KVM: arm64: nv: Use FEAT_PAuth2 XOR semantics in kvm_auth_eretax()
   - 发件人: Colton Lewis <coltonlewis@google.com>

---

### Thread 32: [PATCH] KVM: selftests: arm64: Test pre-fault -EINTR and 32-bit EL1 SEA before first run

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 18 Dec 2026 14:04:34 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 2454 tokens)

#### 📝 邮件列表

1. **[12-18 14:04]** [PATCH] KVM: selftests: arm64: Test pre-fault -EINTR and 32-bit EL1 SEA before first run
   - 发件人: Jia He <justin.he@arm.com>
2. **[12-18 14:13]** Re: [PATCH] KVM: selftests: arm64: Test pre-fault -EINTR and 32-bit
 EL1 SEA before first run
   - 发件人: sashiko-bot@kernel.org

---

### Thread 33: [PATCH v4 2/5] arm64: tlb: Add tlbi workaround for
 FUJITSU-MONAKA Erratum E#030001

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Wed, 16 Dec 2026 13:13:34 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 414 tokens)

#### 📝 邮件列表

1. **[12-16 13:13]** Re: [PATCH v4 2/5] arm64: tlb: Add tlbi workaround for
 FUJITSU-MONAKA Erratum E#030001
   - 发件人: Will Deacon <will@kernel.org>
2. **[12-16 19:24]** Re: [PATCH v4 5/5] arm64: Add workaround to replace WFE with NOP for
 FUJITSU-MONAKA Erratum E#030004
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>

---

### Thread 34: [PATCH v2] KVM: arm64: gic-v5: Limit IRS_IDR2.ID_BITS to 16 bits

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Wed,  2 Dec 2026 10:05:59 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 320 tokens)

#### 📝 邮件列表

1. **[12-02 10:05]** [PATCH v2] KVM: arm64: gic-v5: Limit IRS_IDR2.ID_BITS to 16 bits
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[12-16 10:55]** Re: [PATCH v2] KVM: arm64: gic-v5: Limit IRS_IDR2.ID_BITS to 16 bits
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 35: [PATCH v2] KVM: arm64: Skip deferred TLB invalidation for empty
 unmaps

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 10 Dec 2026 13:45:29 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 327 tokens)

#### 📝 邮件列表

1. **[12-10 13:45]** [PATCH v2] KVM: arm64: Skip deferred TLB invalidation for empty
 unmaps
   - 发件人: Atish Patra <atish.patra@linux.dev>
2. **[12-16 10:55]** Re: [PATCH v2] KVM: arm64: Skip deferred TLB invalidation for empty unmaps
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 36: [PATCH v3] KVM: arm64: Only emulate an SError's entry for vCPUs
 with NV

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Wed, 16 Dec 2026 17:54:08 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 787 tokens)

#### 📝 邮件列表

1. **[12-16 17:54]** Re: [PATCH v3] KVM: arm64: Only emulate an SError's entry for vCPUs
 with NV
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-16 17:29]** Re: [PATCH v3] KVM: arm64: Only emulate an SError's entry for vCPUs with NV
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 37: [PATCH v11 00/31] ARM64 PMU Partitioning

**📧 邮件数**: 2 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 11 Dec 2026 18:22:07 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 387 tokens)

#### 📝 邮件列表

1. **[12-11 18:22]** [PATCH v11 00/31] ARM64 PMU Partitioning
   - 发件人: Colton Lewis <coltonlewis@google.com>
2. **[12-15 22:33]** Re: [PATCH v11 00/31] ARM64 PMU Partitioning
   - 发件人: Colton Lewis <coltonlewis@google.com>

---

### Thread 38: [PATCH] KVM: arm64: Set PG_mte_tagged before copying MTE tags
 from userspace

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Thu, 17 Dec 2026 14:48:40 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 165 tokens)

#### 📝 邮件列表

1. **[12-17 14:48]** Re: [PATCH] KVM: arm64: Set PG_mte_tagged before copying MTE tags
 from userspace
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>

---

### Thread 39: [PATCH v5] KVM: arm64: Trap guest MPAM accesses whenever MPAM is implemented

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 16 Dec 2026 10:55:35 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 140 tokens)

#### 📝 邮件列表

1. **[12-16 10:55]** Re: [PATCH v5] KVM: arm64: Trap guest MPAM accesses whenever MPAM is implemented
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 40: [PATCH] KVM: arm64: Use %pe to log PMU event creation failures

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Tue, 15 Dec 2026 20:52:33 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 335 tokens)

#### 📝 邮件列表

1. **[12-15 20:52]** [PATCH] KVM: arm64: Use %pe to log PMU event creation failures
   - 发件人: Baran Tuna <barant@fastmail.com>

---

### Thread 41: [PATCH] KVM: arm64: nv: Apply L1's ECV trapping at L2

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Tue, 15 Dec 2026 16:08:25 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 382 tokens)

#### 📝 邮件列表

1. **[12-15 16:08]** [PATCH] KVM: arm64: nv: Apply L1's ECV trapping at L2
   - 发件人: Kajetan Puchalski <kajetan.puchalski@arm.com>

---

## 📌 RFC

共 3 个 thread

---

### Thread 1: [RFC v2] OrphanVM: The Caretaker approach for Live Update

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Sun,  6 Dec 2026 23:08:43 -0500

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 1426 tokens)

#### 📝 邮件列表

1. **[12-06 23:08]** [RFC v2] OrphanVM: The Caretaker approach for Live Update
   - 发件人: Pasha Tatashin <tatashin@kernel.org>
2. **[12-14 22:14]** Re: [RFC v2] OrphanVM: The Caretaker approach for Live Update
   - 发件人: Saravanan D <saravanand@crusoe.ai>

---

### Thread 2: [RFC PATCH 1/1] KVM: arm64: nv: TLBI shadow stage2 after write-protection

**📧 邮件数**: 2 | **👥 参与者**: 1 | **📅 开始时间**: Wed,  9 Dec 2026 17:27:18 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 418 tokens)

#### 📝 邮件列表

1. **[12-09 17:27]** [RFC PATCH 1/1] KVM: arm64: nv: TLBI shadow stage2 after write-protection
   - 发件人: Leonardo Bras <leo.bras@arm.com>
2. **[12-14 14:52]** Re: [RFC PATCH 1/1] KVM: arm64: nv: TLBI shadow stage2 after write-protection
   - 发件人: Leonardo Bras <leo.bras@arm.com>

---

### Thread 3: [RFC 0/6] KVM: arm64: Add support for virt TLBID

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Thu, 17 Dec 2026 15:17:48 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 203 tokens)

#### 📝 邮件列表

1. **[12-17 15:17]** Re: [RFC 0/6] KVM: arm64: Add support for virt TLBID
   - 发件人: Kristina =?utf-8?Q?Mart=C5=A1enko?= <kristina.martsenko@arm.com>

---

## 📌 Bug Report

共 1 个 thread

---

### Thread 1: Test failures in pre_fault_memory_test in -next

**📧 邮件数**: 3 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 17 Dec 2026 15:34:41 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 2865 tokens)

#### 📝 邮件列表

1. **[12-17 15:34]** Test failures in pre_fault_memory_test in -next
   - 发件人: Mark Brown <broonie@kernel.org>
2. **[12-17 08:48]** Re: Test failures in pre_fault_memory_test in -next
   - 发件人: Sean Christopherson <seanjc@google.com>
3. **[12-17 10:07]** Re: Test failures in pre_fault_memory_test in -next
   - 发件人: Oliver Upton <oupton@kernel.org>

---

## 📌 GIT PULL

共 2 个 thread

---

### Thread 1: [GIT PULL] KVM/arm64 updates for Linux 7.4

**📧 邮件数**: 8 | **👥 参与者**: 4 | **📅 开始时间**: Wed, 16 Dec 2026 18:06:47 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:8, 1589 tokens)

#### 📝 邮件列表

1. **[12-16 18:06]** Re: [GIT PULL] KVM/arm64 updates for Linux 7.4
   - 发件人: Dmytro Maluka <dmaluka@chromium.org>
2. **[12-16 21:48]** Re: [GIT PULL] KVM/arm64 updates for Linux 7.4
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-16 14:32]** Re: [GIT PULL] KVM/arm64 updates for Linux 7.4
   - 发件人: Sean Christopherson <seanjc@google.com>
4. **[12-17 00:44]** Re: [GIT PULL] KVM/arm64 updates for Linux 7.4
   - 发件人: Dmytro Maluka <dmaluka@chromium.org>
5. **[12-17 08:05]** Re: [GIT PULL] KVM/arm64 updates for Linux 7.4
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-17 08:35]** Re: [GIT PULL] KVM/arm64 updates for Linux 7.4
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[12-17 11:56]** Re: [GIT PULL] KVM/arm64 updates for Linux 7.4
   - 发件人: Dmytro Maluka <dmaluka@chromium.org>
8. **[12-18 17:16]** Re: [GIT PULL] KVM/arm64 updates for Linux 7.4
   - 发件人: Paolo Bonzini <pbonzini@redhat.com>

---

### Thread 2: [GIT PULL] KVM/arm64 updates for 7.5

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Wed, 16 Dec 2026 10:54:12 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 2840 tokens)

#### 📝 邮件列表

1. **[12-16 10:54]** [GIT PULL] KVM/arm64 updates for 7.5
   - 发件人: Oliver Upton <oupton@kernel.org>
2. **[12-18 17:42]** Re: [GIT PULL] KVM/arm64 updates for 7.5
   - 发件人: Paolo Bonzini <pbonzini@redhat.com>

---

