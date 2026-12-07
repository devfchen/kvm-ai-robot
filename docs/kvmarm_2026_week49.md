# KVMARM 邮件列表 AI 总结报告

**生成时间**: 2026-12-07 06:28:19

**分析周期**: 最近 7 天

## 📊 总体统计

- **总邮件数**: 651
- **总 Thread 数**: 60
- **大型 Thread** (>20封): 8 个

### 分类分布

- **PATCH**: 55 threads (624 邮件)
- **RFC**: 5 threads (27 邮件)

---

## 📌 PATCH

共 55 个 thread

---

### Thread 1: [PATCH v6 00/24] Huge mapping support for protected VMs

**📧 邮件数**: 38 | **👥 参与者**: 3 | **📅 开始时间**: Thu,  3 Dec 2026 11:51:45 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:38, 44321 tokens)

#### 📝 邮件列表

1. **[12-03 11:51]** [PATCH v6 00/24] Huge mapping support for protected VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
2. **[12-03 11:51]** [PATCH v6 01/24] KVM: arm64: Introduce kvm_pgtable_stage2_table_install()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
3. **[12-03 11:51]** [PATCH v6 02/24] KVM: arm64: Preserve idmap stage-2 entries on block split
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
4. **[12-03 11:51]** [PATCH v6 03/24] KVM: arm64: Allow block-level stage-2 annotation
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
5. **[12-03 11:51]** [PATCH v6 04/24] KVM: arm64: Use block-level annotations when setting
 up the host stage-2
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
6. **[12-03 11:51]** [PATCH v6 05/24] KVM: arm64: Make pKVM ownership selftest an HVC
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
7. **[12-03 11:51]** [PATCH v6 06/24] KVM: arm64: Reject zero-sized ranges in pfn_range_is_valid()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
8. **[12-03 11:51]** [PATCH v6 07/24] KVM: arm64: Add a range to __pkvm_host_share/unshare_hyp()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
9. **[12-03 11:51]** [PATCH v6 08/24] KVM: arm64: Add a range to __pkvm_host_donate_guest()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
10. **[12-03 11:51]** [PATCH v6 09/24] KVM: arm64: Add a range to hyp_poison_page()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
11. **[12-03 11:51]** [PATCH v6 10/24] KVM: arm64: Add a range to __pkvm_host_reclaim_guest()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
12. **[12-03 11:51]** [PATCH v6 11/24] KVM: arm64: Add a range to __pkvm_guest_share_host()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
13. **[12-03 11:51]** [PATCH v6 12/24] KVM: arm64: Add a range to __pkvm_guest_unshare_host()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
14. **[12-03 11:51]** [PATCH v6 13/24] KVM: arm64: Handle huge mappings in __pkvm_host_force_reclaim_page_guest()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
15. **[12-03 11:51]** [PATCH v6 14/24] KVM: arm64: Handle huge mappings in __pkvm_vcpu_in_poison_fault()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
16. **[12-03 11:52]** [PATCH v6 15/24] KVM: arm64: Add a range to pKVM ownership selftest
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
17. **[12-03 11:52]** [PATCH v6 16/24] KVM: arm64: Warn on pKVM guest stage-2 block collapse
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
18. **[12-03 11:52]** [PATCH v6 17/24] KVM: arm64: Add vcpu conduit for pkvm_hyp_req
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
19. **[12-03 11:52]** [PATCH v6 18/24] KVM: arm64: Factor out host_stage2_encode_annotation()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
20. **[12-03 11:52]** [PATCH v6 19/24] KVM: arm64: Return VM handle from host_stage2_decode_gfn_meta()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
21. **[12-03 11:52]** [PATCH v6 20/24] KVM: arm64: Add __pkvm_host_split_guest HVC
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
22. **[12-03 11:52]** [PATCH v6 21/24] KVM: arm64: Extend pKVM page ownership selftests to
 cover guest block split
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
23. **[12-03 11:52]** [PATCH v6 22/24] KVM: arm64: Add PKVM_HYP_REQ_SPLIT
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
24. **[12-03 11:52]** [PATCH v6 23/24] KVM: arm64: Raise PKVM_HYP_REQ_SPLIT on guest to
 host sharing
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
25. **[12-03 11:52]** [PATCH v6 24/24] KVM: arm64: Stage-2 huge mappings for protected VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
26. **[12-03 12:07]** Re: [PATCH v6 01/24] KVM: arm64: Introduce
 kvm_pgtable_stage2_table_install()
   - 发件人: sashiko-bot@kernel.org
27. **[12-03 12:30]** Re: [PATCH v6 02/24] KVM: arm64: Preserve idmap stage-2 entries on
 block split
   - 发件人: sashiko-bot@kernel.org
28. **[12-03 12:52]** Re: [PATCH v6 03/24] KVM: arm64: Allow block-level stage-2
 annotation
   - 发件人: sashiko-bot@kernel.org
29. **[12-03 13:46]** Re: [PATCH v6 07/24] KVM: arm64: Add a range to
 __pkvm_host_share/unshare_hyp()
   - 发件人: sashiko-bot@kernel.org
30. **[12-03 14:26]** Re: [PATCH v6 09/24] KVM: arm64: Add a range to hyp_poison_page()
   - 发件人: sashiko-bot@kernel.org
31. **[12-03 14:47]** Re: [PATCH v6 10/24] KVM: arm64: Add a range to
 __pkvm_host_reclaim_guest()
   - 发件人: sashiko-bot@kernel.org
32. **[12-03 15:37]** Re: [PATCH v6 13/24] KVM: arm64: Handle huge mappings in
 __pkvm_host_force_reclaim_page_guest()
   - 发件人: sashiko-bot@kernel.org
33. **[12-03 16:17]** Re: [PATCH v6 15/24] KVM: arm64: Add a range to pKVM ownership
 selftest
   - 发件人: sashiko-bot@kernel.org
34. **[12-03 17:07]** Re: [PATCH v6 17/24] KVM: arm64: Add vcpu conduit for pkvm_hyp_req
   - 发件人: sashiko-bot@kernel.org
35. **[12-03 17:49]** Re: [PATCH v6 20/24] KVM: arm64: Add __pkvm_host_split_guest HVC
   - 发件人: sashiko-bot@kernel.org
36. **[12-03 19:27]** Re: [PATCH v6 00/24] Huge mapping support for protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
37. **[12-03 19:28]** Re: [PATCH v6 24/24] KVM: arm64: Stage-2 huge mappings for
 protected VMs
   - 发件人: sashiko-bot@kernel.org
38. **[12-04 14:50]** Re: [PATCH v6 24/24] KVM: arm64: Stage-2 huge mappings for protected
 VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>

---

### Thread 2: [PATCH v5 00/25] Huge mapping support for protected VMs

**📧 邮件数**: 35 | **👥 参与者**: 4 | **📅 开始时间**: Mon, 30 Nov 2026 15:56:44 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:35, 43388 tokens)

#### 📝 邮件列表

1. **[11-30 15:56]** [PATCH v5 00/25] Huge mapping support for protected VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
2. **[11-30 15:56]** [PATCH v5 01/25] KVM: arm64: Prefault host stage-2 entries on block split
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
3. **[11-30 15:56]** [PATCH v5 02/25] KVM: arm64: Propagate host stage-2 annotated entries
 on block split
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
4. **[11-30 15:56]** [PATCH v5 03/25] KVM: arm64: Allow block-level stage-2 annotation
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
5. **[11-30 15:56]** [PATCH v5 04/25] KVM: arm64: Use block-level annotations when setting
 up the host stage-2
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
6. **[11-30 15:56]** [PATCH v5 05/25] KVM: arm64: Make pKVM ownership selftest an HVC
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
7. **[11-30 15:56]** [PATCH v5 06/25] KVM: arm64: Reject zero-sized ranges in pfn_range_is_valid()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
8. **[11-30 15:56]** [PATCH v5 07/25] KVM: arm64: Add a range to __pkvm_host_share/unshare_hyp()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
9. **[11-30 15:56]** [PATCH v5 08/25] KVM: arm64: Add a range to __pkvm_host_donate_guest()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
10. **[11-30 15:56]** [PATCH v5 09/25] KVM: arm64: Add a range to hyp_poison_page()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
11. **[11-30 15:56]** [PATCH v5 10/25] KVM: arm64: Add a range to __pkvm_host_reclaim_guest()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
12. **[11-30 15:56]** [PATCH v5 11/25] KVM: arm64: Add a range to __pkvm_guest_share_host()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
13. **[11-30 15:56]** [PATCH v5 12/25] KVM: arm64: Add a range to __pkvm_guest_unshare_host()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
14. **[11-30 15:56]** [PATCH v5 13/25] KVM: arm64: Handle huge mappings in __pkvm_host_force_reclaim_page_guest()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
15. **[11-30 15:56]** [PATCH v5 14/25] KVM: arm64: Handle huge mappings in __pkvm_vcpu_in_poison_fault()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
16. **[11-30 15:56]** [PATCH v5 15/25] KVM: arm64: Add a range to pKVM ownership selftest
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
17. **[11-30 15:57]** [PATCH v5 16/25] KVM: arm64: Warn on pKVM guest stage-2 block collapse
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
18. **[11-30 15:57]** [PATCH v5 17/25] KVM: arm64: Add vcpu conduit for pkvm_hyp_req
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
19. **[11-30 15:57]** [PATCH v5 18/25] KVM: arm64: Introduce kvm_pgtable_stage2_table_install()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
20. **[11-30 15:57]** [PATCH v5 19/25] KVM: arm64: Factor out host_stage2_encode_annotation()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
21. **[11-30 15:57]** [PATCH v5 20/25] KVM: arm64: Return VM handle from host_stage2_decode_gfn_meta()
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
22. **[11-30 15:57]** [PATCH v5 21/25] KVM: arm64: Add __pkvm_host_split_guest HVC
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
23. **[11-30 15:57]** [PATCH v5 22/25] KVM: arm64: Extend pKVM page ownership selftests to
 cover guest block split
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
24. **[11-30 15:57]** [PATCH v5 23/25] KVM: arm64: Add PKVM_HYP_REQ_SPLIT
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
25. **[11-30 15:57]** [PATCH v5 24/25] KVM: arm64: Raise PKVM_HYP_REQ_SPLIT on guest to
 host sharing
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
26. **[11-30 15:57]** [PATCH v5 25/25] KVM: arm64: Stage-2 huge mappings for protected VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
27. **[11-30 16:38]** Re: [PATCH v5 25/25] KVM: arm64: Stage-2 huge mappings for
 protected VMs
   - 发件人: sashiko-bot@kernel.org
28. **[11-30 18:52]** Re: [PATCH v5 01/25] KVM: arm64: Prefault host stage-2 entries on
 block split
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
29. **[11-30 21:01]** Re: [PATCH v5 25/25] KVM: arm64: Stage-2 huge mappings for protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
30. **[11-30 21:33]** Re: [PATCH v5 00/25] Huge mapping support for protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
31. **[11-30 23:34]** Re: [PATCH v5 01/25] KVM: arm64: Prefault host stage-2 entries on
 block split
   - 发件人: Oliver Upton <oupton@kernel.org>
32. **[12-02 10:26]** Re: [PATCH v5 25/25] KVM: arm64: Stage-2 huge mappings for protected
 VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
33. **[12-02 10:26]** Re: [PATCH v5 25/25] KVM: arm64: Stage-2 huge mappings for protected
 VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
34. **[12-02 10:27]** Re: [PATCH v5 00/25] Huge mapping support for protected VMs
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
35. **[12-02 10:29]** Re: [PATCH v5 01/25] KVM: arm64: Prefault host stage-2 entries on
 block split
   - 发件人: Vincent Donnefort <vdonnefort@google.com>

---

### Thread 3: [PATCH v11 00/23] coco: guest: Add a shared-granule allocator for host-shared memory

**📧 邮件数**: 32 | **👥 参与者**: 7 | **📅 开始时间**: Wed,  2 Dec 2026 15:24:23 +0530

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:32, 31951 tokens)

#### 📝 邮件列表

1. **[12-02 15:24]** [PATCH v11 00/23] coco: guest: Add a shared-granule allocator for host-shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
2. **[12-02 15:24]** [PATCH v11 01/23] MAINTAINERS: Add CoCo memory sharing and encryption entry
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
3. **[12-02 15:24]** [PATCH v11 02/23] mm: Add an allocator for CoCo shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
4. **[12-02 15:24]** [PATCH v11 03/23] x86/mm: Use the non-zeroing decryption helper for VGA mappings
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
5. **[12-02 15:24]** [PATCH v11 04/23] s390/mm: Clear memory before making it shared
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
6. **[12-02 15:24]** [PATCH v11 05/23] powerpc/pseries: Clear memory after making it shared
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
7. **[12-02 15:24]** [PATCH v11 06/23] arm64: Zero memory during private-to-shared transitions
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
8. **[12-02 15:24]** [PATCH v11 07/23] x86/mm: Clear memory after successful decryption transitions
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
9. **[12-02 15:24]** [PATCH v11 08/23] mm: Document zeroing by set_memory_decrypted() and update the fallback
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
10. **[12-02 15:24]** [PATCH v11 09/23] drivers: hv: Remove redundant clearing after decryption
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
11. **[12-02 15:24]** [PATCH v11 10/23] x86/kvmclock: Avoid clearing decrypted clock memory twice
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
12. **[12-02 15:24]** [PATCH v11 11/23] dma-direct: Avoid redundant clearing of shared allocations
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
13. **[12-02 15:24]** [PATCH v11 12/23] mm: Avoid zeroing CoCo shared allocations twice
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
14. **[12-02 15:24]** [PATCH v11 13/23] irqchip/gic-v3-its: Resolve the default NUMA node explicitly
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
15. **[12-02 15:24]** [PATCH v11 14/23] irqchip/gic-v3-its: Allocate shared tables using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
16. **[12-02 15:24]** [PATCH v11 15/23] dma-contiguous: Derive shared alignment from DMA attributes
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
17. **[12-02 15:24]** [PATCH v11 16/23] dma-pool: Align shared atomic pools to the CoCo sharing granule
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
18. **[12-02 15:24]** [PATCH v11 17/23] dma-direct: Align CoCo shared DMA allocations to the shared granule size
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
19. **[12-02 15:24]** [PATCH v11 18/23] swiotlb: Align shared IO TLB pools to the shared granule size
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
20. **[12-02 15:24]** [PATCH v11 19/23] swiotlb: Use the common CoCo memory transition helpers
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
21. **[12-02 15:24]** [PATCH v11 20/23] swiotlb: Reject misaligned restricted DMA pools for CoCo guests
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
22. **[12-02 15:24]** [PATCH v11 21/23] dma-buf: system_heap: Limit scatterlist entries to the buffer size
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
23. **[12-02 15:24]** [PATCH v11 22/23] dma-buf: system_heap: Allocate shared buffers using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
24. **[12-02 15:24]** [PATCH v11 23/23] swiotlb: Make rounded shared pool capacity allocatable
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
25. **[12-02 10:57]** Re: [PATCH v11 04/23] s390/mm: Clear memory before making it shared
   - 发件人: Christian Borntraeger <borntraeger@linux.ibm.com>
26. **[12-02 07:06]** Re: [PATCH v11 00/23] coco: guest: Add a shared-granule allocator for
 host-shared memory
   - 发件人: Dave Hansen <dave.hansen@intel.com>
27. **[12-03 15:39]** Re: [PATCH v11 00/23] coco: guest: Add a shared-granule allocator
 for host-shared memory
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
28. **[12-03 10:16]** Re: [PATCH v11 14/23] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: sashiko-bot@kernel.org
29. **[12-03 14:13]** Re: [PATCH v11 15/23] dma-contiguous: Derive shared alignment from
 DMA attributes
   - 发件人: Marek Szyprowski <m.szyprowski@samsung.com>
30. **[12-03 20:26]** Re: [PATCH v11 15/23] dma-contiguous: Derive shared alignment from
 DMA attributes
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
31. **[12-03 11:36]** Re: [PATCH v11 15/23] dma-contiguous: Derive shared alignment from
 DMA attributes
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>
32. **[12-03 11:40]** Re: [PATCH v11 15/23] dma-contiguous: Derive shared alignment from
 DMA attributes
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>

---

### Thread 4: [PATCH v6 00/11] KVM: arm64: CCA: Prepare Realm memory management

**📧 邮件数**: 31 | **👥 参与者**: 5 | **📅 开始时间**: Fri,  4 Dec 2026 11:57:07 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:31, 26209 tokens)

#### 📝 邮件列表

1. **[12-04 11:57]** [PATCH v6 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
2. **[12-04 11:57]** [PATCH v6 01/11] KVM: arm64: CCA: Introduce Realms
   - 发件人: Steven Price <steven.price@arm.com>
3. **[12-04 11:57]** [PATCH v6 02/11] KVM: arm64: Pass range filter to stage2_unmap_range
   - 发件人: Steven Price <steven.price@arm.com>
4. **[12-04 11:57]** [PATCH v6 03/11] KVM: arm64: Dispatch stage-2 destruction by VM flavor
   - 发件人: Steven Price <steven.price@arm.com>
5. **[12-04 11:57]** [PATCH v6 04/11] KVM: arm64: CCA: Add basic infrastructure for creating a realm
   - 发件人: Steven Price <steven.price@arm.com>
6. **[12-04 11:57]** [PATCH v6 05/11] KVM: arm64: CCA: Add Realm RTT mapping and invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
7. **[12-04 11:57]** [PATCH v6 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
8. **[12-04 11:57]** [PATCH v6 07/11] KVM: arm64: CCA: Restrict Realm memslots to the lower IPA half
   - 发件人: Steven Price <steven.price@arm.com>
9. **[12-04 11:57]** [PATCH v6 08/11] KVM: arm64: CCA: Advertise private memory support for Realms
   - 发件人: Steven Price <steven.price@arm.com>
10. **[12-04 11:57]** [PATCH v6 09/11] KVM: arm64: Select protected VM behaviour by VM flavour
   - 发件人: Steven Price <steven.price@arm.com>
11. **[12-04 11:57]** [PATCH v6 10/11] KVM: arm64: CCA: Support runtime faulting of memory
   - 发件人: Steven Price <steven.price@arm.com>
12. **[12-04 11:57]** [PATCH v6 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU operations
   - 发件人: Steven Price <steven.price@arm.com>
13. **[12-04 12:15]** Re: [PATCH v6 04/11] KVM: arm64: CCA: Add basic infrastructure for
 creating a realm
   - 发件人: sashiko-bot@kernel.org
14. **[12-04 12:23]** Re: [PATCH v6 08/11] KVM: arm64: CCA: Advertise private memory
 support for Realms
   - 发件人: sashiko-bot@kernel.org
15. **[12-04 12:28]** Re: [PATCH v6 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: sashiko-bot@kernel.org
16. **[12-04 12:28]** Re: [PATCH v6 05/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: sashiko-bot@kernel.org
17. **[12-04 12:39]** Re: [PATCH v6 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: sashiko-bot@kernel.org
18. **[12-04 12:44]** Re: [PATCH v6 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: sashiko-bot@kernel.org
19. **[12-04 13:21]** Re: [PATCH v6 09/11] KVM: arm64: Select protected VM behaviour by VM flavour
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
20. **[12-05 00:32]** Re: [PATCH v6 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
21. **[12-05 00:48]** Re: [PATCH v6 07/11] KVM: arm64: CCA: Restrict Realm memslots to the
 lower IPA half
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
22. **[12-05 01:07]** Re: [PATCH v6 01/11] KVM: arm64: CCA: Introduce Realms
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
23. **[12-04 16:27]** Re: [PATCH v6 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Steven Price <steven.price@arm.com>
24. **[12-04 16:27]** Re: [PATCH v6 07/11] KVM: arm64: CCA: Restrict Realm memslots to the
 lower IPA half
   - 发件人: Steven Price <steven.price@arm.com>
25. **[12-05 01:30]** Re: [PATCH v6 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
26. **[12-04 17:05]** Re: [PATCH v6 01/11] KVM: arm64: CCA: Introduce Realms
   - 发件人: Steven Price <steven.price@arm.com>
27. **[12-05 11:51]** Re: [PATCH v6 05/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
28. **[12-06 23:04]** Re: [PATCH v6 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
29. **[12-06 23:08]** Re: [PATCH v6 09/11] KVM: arm64: Select protected VM behaviour by VM
 flavour
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
30. **[12-06 23:29]** Re: [PATCH v6 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
31. **[12-06 23:48]** Re: [PATCH v6 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU
 operations
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>

---

### Thread 5: [PATCH v5 00/11] KVM: arm64: CCA: Prepare Realm memory management

**📧 邮件数**: 31 | **👥 参与者**: 5 | **📅 开始时间**: Mon, 30 Nov 2026 14:25:21 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:31, 26210 tokens)

#### 📝 邮件列表

1. **[11-30 14:25]** [PATCH v5 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
2. **[11-30 14:25]** [PATCH v5 01/11] KVM: arm64: guest_memfd: Drop mmap requirement for memslots
   - 发件人: Steven Price <steven.price@arm.com>
3. **[11-30 14:25]** [PATCH v5 02/11] KVM: arm64: CCA: Introduce Realms
   - 发件人: Steven Price <steven.price@arm.com>
4. **[11-30 14:25]** [PATCH v5 03/11] KVM: arm64: Pass range filter to stage2_unmap_range
   - 发件人: Steven Price <steven.price@arm.com>
5. **[11-30 14:25]** [PATCH v5 04/11] KVM: arm64: Dispatch stage-2 destruction by VM flavor
   - 发件人: Steven Price <steven.price@arm.com>
6. **[11-30 14:25]** [PATCH v5 05/11] KVM: arm64: CCA: Add basic infrastructure for creating a realm
   - 发件人: Steven Price <steven.price@arm.com>
7. **[11-30 14:25]** [PATCH v5 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
8. **[11-30 14:25]** [PATCH v5 07/11] KVM: arm64: CCA: Add Realm RTT mapping and invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
9. **[11-30 14:25]** [PATCH v5 08/11] KVM: arm64: CCA: Restrict Realm memslots to the lower IPA half
   - 发件人: Steven Price <steven.price@arm.com>
10. **[11-30 14:25]** [PATCH v5 09/11] KVM: arm64: CCA: Advertise private memory support for Realms
   - 发件人: Steven Price <steven.price@arm.com>
11. **[11-30 14:25]** [PATCH v5 10/11] KVM: arm64: CCA: Support runtime faulting of memory
   - 发件人: Steven Price <steven.price@arm.com>
12. **[11-30 14:25]** [PATCH v5 11/11] KVM: arm64: CCA: Add Realm stage-2 MMU operations
   - 发件人: Steven Price <steven.price@arm.com>
13. **[11-30 14:53]** Re: [PATCH v5 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: sashiko-bot@kernel.org
14. **[11-30 14:58]** Re: [PATCH v5 01/11] KVM: arm64: guest_memfd: Drop mmap requirement
 for memslots
   - 发件人: sashiko-bot@kernel.org
15. **[11-30 14:58]** Re: [PATCH v5 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: sashiko-bot@kernel.org
16. **[11-30 15:40]** Re: [PATCH v5 01/11] KVM: arm64: guest_memfd: Drop mmap requirement
 for memslots
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
17. **[11-30 15:41]** Re: [PATCH v5 01/11] KVM: arm64: guest_memfd: Drop mmap requirement
 for memslots
   - 发件人: Steven Price <steven.price@arm.com>
18. **[12-01 16:56]** Re: [PATCH v5 05/11] KVM: arm64: CCA: Add basic infrastructure for
 creating a realm
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
19. **[12-01 18:39]** Re: [PATCH v5 08/11] KVM: arm64: CCA: Restrict Realm memslots to the
 lower IPA half
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
20. **[12-01 19:55]** Re: [PATCH v5 10/11] KVM: arm64: CCA: Support runtime faulting of memory
   - 发件人: Fuad Tabba <tabba@google.com>
21. **[12-01 23:15]** Re: [PATCH v5 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
22. **[12-01 23:17]** Re: [PATCH v5 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
23. **[12-01 23:23]** Re: [PATCH v5 09/11] KVM: arm64: CCA: Advertise private memory
 support for Realms
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
24. **[12-02 13:45]** Re: [PATCH v5 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
25. **[12-02 11:49]** Re: [PATCH v5 06/11] KVM: arm64: CCA: Destroy RTTs
   - 发件人: Steven Price <steven.price@arm.com>
26. **[12-02 11:49]** Re: [PATCH v5 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
27. **[12-03 09:24]** Re: [PATCH v5 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
28. **[12-03 09:35]** Re: [PATCH v5 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Steven Price <steven.price@arm.com>
29. **[12-03 09:49]** Re: [PATCH v5 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Steven Price <steven.price@arm.com>
30. **[12-03 09:49]** Re: [PATCH v5 07/11] KVM: arm64: CCA: Add Realm RTT mapping and
 invalidation helpers
   - 发件人: Steven Price <steven.price@arm.com>
31. **[12-03 10:32]** Re: [PATCH v5 10/11] KVM: arm64: CCA: Support runtime faulting of
 memory
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>

---

### Thread 6: [PATCH v4 00/25] KVM: s390: arm64: System Registers

**📧 邮件数**: 27 | **👥 参与者**: 6 | **📅 开始时间**: Fri, 27 Nov 2026 15:22:03 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:11 新:16, 18989 tokens)

#### 📝 邮件列表

1. **[11-27 15:22]** [PATCH v4 00/25] KVM: s390: arm64: System Registers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
2. **[11-27 15:22]** [PATCH v4 06/25] arm64: Prepare headers for sysreg sharing with
 s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
3. **[11-27 15:22]** [PATCH v4 08/25] KVM: s390: arm64: Prepare for sharing arm64 SVE
 and ftr-reg code
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
4. **[11-27 15:22]** [PATCH v4 10/25] KVM: arm64: Share system register code with s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
5. **[11-27 15:22]** [PATCH v4 11/25] s390: tools: Share arm64/kvm headers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
6. **[11-27 15:22]** [PATCH v4 12/25] s390: Add range check asm macro
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
7. **[11-27 15:22]** [PATCH v4 13/25] s390: Read/write ARM system registers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
8. **[11-27 15:22]** [PATCH v4 14/25] s390: Query arm guest time
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
9. **[11-27 15:22]** [PATCH v4 18/25] KVM: s390: arm64: Implement arm system register
 managing infrastructure
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
10. **[11-27 15:22]** [PATCH v4 19/25] KVM: s390: arm64: Integrate system registers into
 the host
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
11. **[11-27 14:36]** Re: [PATCH v4 10/25] KVM: arm64: Share system register code with
 s390
   - 发件人: sashiko-bot@kernel.org
12. **[12-03 13:33]** Re: [PATCH v4 08/25] KVM: s390: arm64: Prepare for sharing arm64 SVE
 and ftr-reg code
   - 发件人: Christian Borntraeger <borntraeger@linux.ibm.com>
13. **[12-03 14:06]** Re: [PATCH v4 10/25] KVM: arm64: Share system register code with s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
14. **[12-03 15:05]** Re: (subset) [PATCH v4 00/25] KVM: s390: arm64: System Registers
   - 发件人: Oliver Upton <oupton@kernel.org>
15. **[12-04 07:23]** Re: (subset) [PATCH v4 00/25] KVM: s390: arm64: System Registers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
16. **[12-04 09:01]** Re: [PATCH v4 06/25] arm64: Prepare headers for sysreg sharing with s390
   - 发件人: Marc Zyngier <maz@kernel.org>
17. **[12-04 12:20]** Re: (subset) [PATCH v4 00/25] KVM: s390: arm64: System Registers
   - 发件人: Christian Borntraeger <borntraeger@linux.ibm.com>
18. **[12-04 13:02]** Re: [PATCH v4 11/25] s390: tools: Share arm64/kvm headers
   - 发件人: Heiko Carstens <hca@linux.ibm.com>
19. **[12-04 13:02]** Re: [PATCH v4 12/25] s390: Add range check asm macro
   - 发件人: Heiko Carstens <hca@linux.ibm.com>
20. **[12-04 13:07]** Re: [PATCH v4 13/25] s390: Read/write ARM system registers
   - 发件人: Heiko Carstens <hca@linux.ibm.com>
21. **[12-04 13:11]** Re: [PATCH v4 14/25] s390: Query arm guest time
   - 发件人: Heiko Carstens <hca@linux.ibm.com>
22. **[12-04 13:39]** [PATCH v5] KVM: s390: arm64: Implement arm system register managing infrastructure
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
23. **[12-04 13:42]** [PATCH v5] KVM: s390: arm64: Integrate system registers into the host
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
24. **[12-04 13:59]** [PATCH] arm64: Remove unused gicv5 include
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
25. **[12-04 14:43]** Re: [PATCH v4 00/25] KVM: s390: arm64: System Registers
   - 发件人: Christian Borntraeger <borntraeger@linux.ibm.com>
26. **[12-04 11:53]** Re: [PATCH] arm64: Remove unused gicv5 include
   - 发件人: Oliver Upton <oupton@kernel.org>
27. **[12-04 11:56]** Re: (subset) [PATCH v4 00/25] KVM: s390: arm64: System Registers
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 7: [PATCH v22 00/16] KVM: arm64: Provide guest support for GCS

**📧 邮件数**: 22 | **👥 参与者**: 3 | **📅 开始时间**: Mon, 30 Nov 2026 16:35:41 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:22, 24117 tokens)

#### 📝 邮件列表

1. **[11-30 16:35]** [PATCH v22 00/16] KVM: arm64: Provide guest support for GCS
   - 发件人: Mark Brown <broonie@kernel.org>
2. **[11-30 16:35]** [PATCH v22 01/16] arm64/gcs: Ensure FGTs for EL1 GCS instructions
 are disabled
   - 发件人: Mark Brown <broonie@kernel.org>
3. **[11-30 16:35]** [PATCH v22 02/16] KVM: arm64: Drop the SPSR_EL1 and ELR_EL1 trap
 accessors
   - 发件人: Mark Brown <broonie@kernel.org>
4. **[11-30 16:35]** [PATCH v22 03/16] KVM: arm64: Manage GCS access and registers for
 guests
   - 发件人: Mark Brown <broonie@kernel.org>
5. **[11-30 16:35]** [PATCH v22 04/16] KVM: arm64: Ensure GCS memory effects are
 visible
   - 发件人: Mark Brown <broonie@kernel.org>
6. **[11-30 16:35]** [PATCH v22 05/16] KVM: arm64: Set PSTATE.EXLOCK when entering an
 exception
   - 发件人: Mark Brown <broonie@kernel.org>
7. **[11-30 16:35]** [PATCH v22 06/16] KVM: arm64: Validate GCS exception lock when
 emulating ERET
   - 发件人: Mark Brown <broonie@kernel.org>
8. **[11-30 16:35]** [PATCH v22 07/16] KVM: arm64: Forward GCS exceptions to nested
 guests
   - 发件人: Mark Brown <broonie@kernel.org>
9. **[11-30 16:35]** [PATCH v22 08/16] KVM: arm64: Preserve ISS2.GCS when injecting a
 Data Abort
   - 发件人: Mark Brown <broonie@kernel.org>
10. **[11-30 16:35]** [PATCH v22 09/16] KVM: arm64: Fully implement GCS in the stage-1
 walker
   - 发件人: Mark Brown <broonie@kernel.org>
11. **[11-30 16:35]** [PATCH v22 10/16] KVM: arm64: Allow GCS to be enabled for guests
   - 发件人: Mark Brown <broonie@kernel.org>
12. **[11-30 16:35]** [PATCH v22 11/16] KVM: selftests: arm64: Check invalid feature
 combination handling
   - 发件人: Mark Brown <broonie@kernel.org>
13. **[11-30 16:35]** [PATCH v22 12/16] KVM: selftests: arm64: Add GCS registers to
 get-reg-list
   - 发件人: Mark Brown <broonie@kernel.org>
14. **[11-30 16:35]** [PATCH v22 13/16] KVM: selftests: arm64: Add GCS to set_id_regs
   - 发件人: Mark Brown <broonie@kernel.org>
15. **[11-30 16:35]** [PATCH v22 14/16] KVM: selftests: arm64: Only restore SPSR_EL1 and
 ELR_EL1 if they change
   - 发件人: Mark Brown <broonie@kernel.org>
16. **[11-30 16:35]** [PATCH v22 15/16] tools: Synchronise the kernel esr.h
   - 发件人: Mark Brown <broonie@kernel.org>
17. **[11-30 16:35]** [PATCH v22 16/16] KVM: selftests: arm64: Add GCS EXLOCK exception
 emulation test
   - 发件人: Mark Brown <broonie@kernel.org>
18. **[11-30 16:49]** Re: [PATCH v22 03/16] KVM: arm64: Manage GCS access and registers for guests
   - 发件人: Leonardo Bras <leo.bras@arm.com>
19. **[11-30 16:59]** Re: [PATCH v22 03/16] KVM: arm64: Manage GCS access and registers
 for guests
   - 发件人: Mark Brown <broonie@kernel.org>
20. **[11-30 17:03]** Re: [PATCH v22 04/16] KVM: arm64: Ensure GCS memory effects are
 visible
   - 发件人: sashiko-bot@kernel.org
21. **[11-30 17:05]** Re: [PATCH v22 07/16] KVM: arm64: Forward GCS exceptions to nested
 guests
   - 发件人: sashiko-bot@kernel.org
22. **[11-30 17:16]** Re: [PATCH v22 10/16] KVM: arm64: Allow GCS to be enabled for
 guests
   - 发件人: sashiko-bot@kernel.org

---

### Thread 8: [PATCH v10 00/33] ARM64 PMU Partitioning

**📧 邮件数**: 21 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 19 Nov 2026 18:51:42 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:8 新:13, 3187 tokens)

#### 📝 邮件列表

1. **[11-19 18:51]** [PATCH v10 00/33] ARM64 PMU Partitioning
   - 发件人: Colton Lewis <coltonlewis@google.com>
2. **[11-19 18:51]** [PATCH v10 04/33] KVM: arm64: Use nr_pmu_counters in kvm_pmu_implemented_counter_mask()
   - 发件人: Colton Lewis <coltonlewis@google.com>
3. **[11-19 18:51]** [PATCH v10 12/33] KVM: arm64: Set up FGT for Partitioned PMU
   - 发件人: Colton Lewis <coltonlewis@google.com>
4. **[11-19 18:51]** [PATCH v10 13/33] KVM: arm64: Make __vcpu_rmw_sys_reg() atomic
   - 发件人: Colton Lewis <coltonlewis@google.com>
5. **[11-19 18:51]** [PATCH v10 15/33] KVM: arm64: Construct mdcr_el2 in a local variable
 in kvm_arm_setup_mdcr_el2()
   - 发件人: Colton Lewis <coltonlewis@google.com>
6. **[11-19 18:51]** [PATCH v10 16/33] KVM: arm64: Set up MDCR_EL2 to handle a Partitioned PMU
   - 发件人: Colton Lewis <coltonlewis@google.com>
7. **[11-19 18:52]** [PATCH v10 18/33] KVM: arm64: Enforce PMU event filter at vcpu_load()
   - 发件人: Colton Lewis <coltonlewis@google.com>
8. **[11-25 15:47]** Re: [PATCH v10 00/33] ARM64 PMU Partitioning
   - 发件人: James Clark <james.clark@linaro.org>
9. **[12-01 00:16]** Re: [PATCH v10 00/33] ARM64 PMU Partitioning
   - 发件人: Colton Lewis <coltonlewis@google.com>
10. **[12-01 16:12]** Re: [PATCH v10 04/33] KVM: arm64: Use nr_pmu_counters in
 kvm_pmu_implemented_counter_mask()
   - 发件人: Oliver Upton <oupton@kernel.org>
11. **[12-01 16:50]** Re: [PATCH v10 12/33] KVM: arm64: Set up FGT for Partitioned PMU
   - 发件人: Oliver Upton <oupton@kernel.org>
12. **[12-01 17:08]** Re: [PATCH v10 13/33] KVM: arm64: Make __vcpu_rmw_sys_reg() atomic
   - 发件人: Oliver Upton <oupton@kernel.org>
13. **[12-01 17:13]** Re: [PATCH v10 15/33] KVM: arm64: Construct mdcr_el2 in a local
 variable in kvm_arm_setup_mdcr_el2()
   - 发件人: Oliver Upton <oupton@kernel.org>
14. **[12-01 19:50]** Re: [PATCH v10 16/33] KVM: arm64: Set up MDCR_EL2 to handle a
 Partitioned PMU
   - 发件人: Oliver Upton <oupton@kernel.org>
15. **[12-01 20:11]** Re: [PATCH v10 18/33] KVM: arm64: Enforce PMU event filter at
 vcpu_load()
   - 发件人: Oliver Upton <oupton@kernel.org>
16. **[12-03 18:31]** Re: [PATCH v10 04/33] KVM: arm64: Use nr_pmu_counters in kvm_pmu_implemented_counter_mask()
   - 发件人: Colton Lewis <coltonlewis@google.com>
17. **[12-03 18:34]** Re: [PATCH v10 12/33] KVM: arm64: Set up FGT for Partitioned PMU
   - 发件人: Colton Lewis <coltonlewis@google.com>
18. **[12-03 18:57]** Re: [PATCH v10 13/33] KVM: arm64: Make __vcpu_rmw_sys_reg() atomic
   - 发件人: Colton Lewis <coltonlewis@google.com>
19. **[12-03 19:13]** Re: [PATCH v10 15/33] KVM: arm64: Construct mdcr_el2 in a local
 variable in kvm_arm_setup_mdcr_el2()
   - 发件人: Colton Lewis <coltonlewis@google.com>
20. **[12-03 19:23]** Re: [PATCH v10 18/33] KVM: arm64: Enforce PMU event filter at vcpu_load()
   - 发件人: Colton Lewis <coltonlewis@google.com>
21. **[12-03 21:35]** Re: [PATCH v10 16/33] KVM: arm64: Set up MDCR_EL2 to handle a
 Partitioned PMU
   - 发件人: Colton Lewis <coltonlewis@google.com>

---

### Thread 9: [PATCH v2 0/2] KVM: arm64: nv: Fix stale and duplicate guest S2
 tracking entries

**📧 邮件数**: 20 | **👥 参与者**: 7 | **📅 开始时间**: Mon, 23 Nov 2026 23:26:45 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:7 新:13, 10222 tokens)

#### 📝 邮件列表

1. **[11-23 23:26]** [PATCH v2 0/2] KVM: arm64: nv: Fix stale and duplicate guest S2
 tracking entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
2. **[11-23 23:26]** [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Colton Lewis <coltonlewis@google.com>
3. **[11-24 13:10]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[11-24 20:22]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Colton Lewis <coltonlewis@google.com>
5. **[11-24 20:42]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[11-24 22:16]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Colton Lewis <coltonlewis@google.com>
7. **[11-25 09:56]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in
 compute_tlb_inval_range()
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
8. **[12-02 00:10]** Re: [PATCH v2 1/2] KVM: arm64: nv: Discard undersized TTL hints in compute_tlb_inval_range()
   - 发件人: Colton Lewis <coltonlewis@google.com>
9. **[12-04 09:09]** [PATCH v2 0/2] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Jia He <justin.he@arm.com>
10. **[12-04 09:09]** [PATCH v2 1/2] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Jia He <justin.he@arm.com>
11. **[12-04 09:09]** [PATCH v2 2/2] KVM: selftests: arm64: Test KVM_PRE_FAULT_MEMORY before first KVM_RUN
   - 发件人: Jia He <justin.he@arm.com>
12. **[12-04 09:25]** Re: [PATCH v2 2/2] KVM: selftests: arm64: Test KVM_PRE_FAULT_MEMORY
 before first KVM_RUN
   - 发件人: sashiko-bot@kernel.org
13. **[12-04 09:38]** Re: [PATCH v2 1/2] KVM: arm64: Don't load hardware vCPU state
 before first run
   - 发件人: sashiko-bot@kernel.org
14. **[12-05 02:12]** RE: [PATCH v2 1/2] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Justin He <Justin.He@arm.com>
15. **[12-05 02:14]** RE: [PATCH v2 2/2] KVM: selftests: arm64: Test KVM_PRE_FAULT_MEMORY
 before first KVM_RUN
   - 发件人: Justin He <Justin.He@arm.com>
16. **[12-06 21:23]** [PATCH v2 0/2] KVM: arm64: vgic-v3: Fix the emulated active
 priority for non-default BPRs
   - 发件人: Xuheng Li via B4 Relay <devnull+xuheng.cs.columbia.edu@kernel.org>
17. **[12-06 21:23]** [PATCH v2 1/2] KVM: arm64: vgic-v3: Use the minimal BPR for the
 emulated active priority
   - 发件人: Xuheng Li via B4 Relay <devnull+xuheng.cs.columbia.edu@kernel.org>
18. **[12-06 21:23]** [PATCH v2 2/2] KVM: arm64: selftests: Test non-default binary
 points in vgic_irq
   - 发件人: Xuheng Li via B4 Relay <devnull+xuheng.cs.columbia.edu@kernel.org>
19. **[12-06 21:35]** Re: [PATCH v2 2/2] KVM: arm64: selftests: Test non-default binary
 points in vgic_irq
   - 发件人: sashiko-bot@kernel.org
20. **[12-06 21:40]** Re: [PATCH v2 1/2] KVM: arm64: vgic-v3: Use the minimal BPR for the
 emulated active priority
   - 发件人: sashiko-bot@kernel.org

---

### Thread 10: [PATCH 00/12] KVM: s390: arm64: SMCCC, timers and IRQ line

**📧 邮件数**: 20 | **👥 参与者**: 4 | **📅 开始时间**: Wed, 02 Dec 2026 15:11:38 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:20, 23952 tokens)

#### 📝 邮件列表

1. **[12-02 15:11]** [PATCH 00/12] KVM: s390: arm64: SMCCC, timers and IRQ line
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
2. **[12-02 15:11]** [PATCH 01/12] arm64: Prepare for sharing with s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
3. **[12-02 15:11]** [PATCH 02/12] arm64: Share timer and smccc functionality with s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
4. **[12-02 15:11]** [PATCH 03/12] KVM: arm64: Share timer and smccc code with s390
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
5. **[12-02 15:11]** [PATCH 04/12] KVM: s390: arm64: Use register shadow helper
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
6. **[12-02 15:11]** [PATCH 05/12] KVM: s390: arm64: Shadow the guest timer CVAL
 registers
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
7. **[12-02 15:11]** [PATCH 06/12] KVM: s390: arm64: Use mpstate for guests
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
8. **[12-02 15:11]** [PATCH 07/12] KVM: s390: arm64: Enable full smccc support
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
9. **[12-02 15:11]** [PATCH 08/12] KVM: s390: arm64: Report fwregs to userspace
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
10. **[12-02 15:11]** [PATCH 09/12] KVM: s390: arm64: Provide timer infrastructure
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
11. **[12-02 15:11]** [PATCH 10/12] KVM: s390: arm64: Integrate guest timer
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
12. **[12-02 15:11]** [PATCH 11/12] KVM: s390: arm64: Trap WFx
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
13. **[12-02 15:11]** [PATCH 12/12] KVM: s390: arm64: Add IRQ line
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
14. **[12-02 14:26]** Re: [PATCH 09/12] KVM: s390: arm64: Provide timer infrastructure
   - 发件人: sashiko-bot@kernel.org
15. **[12-02 14:34]** Re: [PATCH 10/12] KVM: s390: arm64: Integrate guest timer
   - 发件人: sashiko-bot@kernel.org
16. **[12-02 14:35]** Re: [PATCH 07/12] KVM: s390: arm64: Enable full smccc support
   - 发件人: sashiko-bot@kernel.org
17. **[12-02 14:54]** Re: [PATCH 12/12] KVM: s390: arm64: Add IRQ line
   - 发件人: sashiko-bot@kernel.org
18. **[12-04 11:15]** Re: [PATCH 01/12] arm64: Prepare for sharing with s390
   - 发件人: Marc Zyngier <maz@kernel.org>
19. **[12-04 12:27]** Re: [PATCH 01/12] arm64: Prepare for sharing with s390
   - 发件人: Andreas Grapentin <gra@linux.ibm.com>
20. **[12-05 18:34]** Re: [PATCH 01/12] arm64: Prepare for sharing with s390
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 11: [PATCH v3 0/4] KVM: arm64: nv: VNCR page mapping fixes

**📧 邮件数**: 20 | **👥 参与者**: 6 | **📅 开始时间**: Sat, 28 Nov 2026 01:14:43 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:5 新:15, 9207 tokens)

#### 📝 邮件列表

1. **[11-28 01:14]** [PATCH v3 0/4] KVM: arm64: nv: VNCR page mapping fixes
   - 发件人: Jia He <justin.he@arm.com>
2. **[11-28 01:14]** [PATCH v3 1/4] KVM: arm64: nv: Locate the VNCR page in the host page from its PA
   - 发件人: Jia He <justin.he@arm.com>
3. **[11-28 01:14]** [PATCH v3 2/4] KVM: arm64: nv: Inject an SEA when the VNCR walk cannot set the AF
   - 发件人: Jia He <justin.he@arm.com>
4. **[11-28 01:14]** [PATCH v3 4/4] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Jia He <justin.he@arm.com>
5. **[11-29 11:52]** Re: [PATCH v3 1/4] KVM: arm64: nv: Locate the VNCR page in the host page from its PA
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[11-30 05:04]** RE: [PATCH v3 1/4] KVM: arm64: nv: Locate the VNCR page in the host
 page from its PA
   - 发件人: Justin He <Justin.He@arm.com>
7. **[12-02 14:32]** Re: [PATCH v3 4/4] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Marc Zyngier <maz@kernel.org>
8. **[12-03 02:32]** RE: [PATCH v3 4/4] KVM: arm64: nv: Allow the L1 VNCR page in
 cacheable PFNMAP memory
   - 发件人: Justin He <Justin.He@arm.com>
9. **[12-03 15:39]** Re: [PATCH v3 2/4] KVM: arm64: nv: Inject an SEA when the VNCR walk
 cannot set the AF
   - 发件人: Yao Yuan <yaoyuan@linux.alibaba.com>
10. **[12-03 08:49]** Re: [PATCH v3 4/4] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Marc Zyngier <maz@kernel.org>
11. **[12-03 10:56]** [PATCH v3 0/4] st64bv0 support in iommu-sva
   - 发件人: Arnd Bergmann <arnd@kernel.org>
12. **[12-03 10:57]** [PATCH v3 1/4] arm64: kvm: save and restore ACCDATA_EL1 if used by host
   - 发件人: Arnd Bergmann <arnd@kernel.org>
13. **[12-03 10:57]** [PATCH v3 2/4] arm64: dynamically enable st64bv0 for SVA
   - 发件人: Arnd Bergmann <arnd@kernel.org>
14. **[12-03 10:57]** [PATCH v3 3/4] arm64: add HWCAP3_LS64_ACCDATA
   - 发件人: Arnd Bergmann <arnd@kernel.org>
15. **[12-03 10:57]** [PATCH v3 4/4] kselftest/arm64: Add HWCAP test for FEAT_LS64_ACCDATA
   - 发件人: Arnd Bergmann <arnd@kernel.org>
16. **[12-03 10:14]** Re: [PATCH v3 4/4] kselftest/arm64: Add HWCAP test for
 FEAT_LS64_ACCDATA
   - 发件人: sashiko-bot@kernel.org
17. **[12-03 10:16]** Re: [PATCH v3 1/4] arm64: kvm: save and restore ACCDATA_EL1 if used
 by host
   - 发件人: sashiko-bot@kernel.org
18. **[12-03 10:19]** Re: [PATCH v3 3/4] arm64: add HWCAP3_LS64_ACCDATA
   - 发件人: sashiko-bot@kernel.org
19. **[12-03 10:26]** Re: [PATCH v3 2/4] arm64: dynamically enable st64bv0 for SVA
   - 发件人: sashiko-bot@kernel.org
20. **[12-03 12:26]** Re: [PATCH v3 1/4] arm64: kvm: save and restore ACCDATA_EL1 if used by host
   - 发件人: Arnd Bergmann <arnd@kernel.org>

---

### Thread 12: [PATCH 00/10] KVM: arm64: GICv4.1 vSGI error handling and VGIC state fixes

**📧 邮件数**: 19 | **👥 参与者**: 3 | **📅 开始时间**: Sun,  6 Dec 2026 13:53:44 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:19, 15712 tokens)

#### 📝 邮件列表

1. **[12-06 13:53]** [PATCH 00/10] KVM: arm64: GICv4.1 vSGI error handling and VGIC state fixes
   - 发件人: Jia He <justin.he@arm.com>
2. **[12-06 13:53]** [PATCH 01/10] KVM: arm64: Preserve vSGI state when pending queries fail
   - 发件人: Jia He <justin.he@arm.com>
3. **[12-06 13:53]** [PATCH 02/10] irqchip/gic-v3-its: Propagate vSGI command queue failures
   - 发件人: Jia He <justin.he@arm.com>
4. **[12-06 13:53]** [PATCH 03/10] KVM: arm64: Stop vSGI enablement on state transfer errors
   - 发件人: Jia He <justin.he@arm.com>
5. **[12-06 13:53]** [PATCH 04/10] KVM: arm64: Check clearing the pending state of vSGIs moved to SW
   - 发件人: Jia He <justin.he@arm.com>
6. **[12-06 13:53]** [PATCH 05/10] KVM: arm64: vgic: Queue pending interrupts when the distributor is enabled
   - 发件人: Jia He <justin.he@arm.com>
7. **[12-06 13:53]** [PATCH 06/10] KVM: arm64: vgic: Pass the enable state of HW SGIs to the ITS
   - 发件人: Jia He <justin.he@arm.com>
8. **[12-06 13:53]** [PATCH 07/10] KVM: arm64: Synchronize vSGI state when restoring GICD_CTLR
   - 发件人: Jia He <justin.he@arm.com>
9. **[12-06 13:53]** [PATCH 08/10] KVM: arm64: selftests: Avoid read-modify-write for GIC write-one registers
   - 发件人: Jia He <justin.he@arm.com>
10. **[12-06 13:53]** [PATCH 09/10] KVM: arm64: selftests: Add vgic_dist_reenable test
   - 发件人: Jia He <justin.he@arm.com>
11. **[12-06 13:53]** [PATCH 10/10] KVM: arm64: selftests: Check SGI delivery after VGIC restore
   - 发件人: Jia He <justin.he@arm.com>
12. **[12-06 14:09]** Re: [PATCH 01/10] KVM: arm64: Preserve vSGI state when pending
 queries fail
   - 发件人: sashiko-bot@kernel.org
13. **[12-06 14:12]** Re: [PATCH 06/10] KVM: arm64: vgic: Pass the enable state of HW
 SGIs to the ITS
   - 发件人: sashiko-bot@kernel.org
14. **[12-06 14:15]** Re: [PATCH 04/10] KVM: arm64: Check clearing the pending state of
 vSGIs moved to SW
   - 发件人: sashiko-bot@kernel.org
15. **[12-06 14:16]** Re: [PATCH 09/10] KVM: arm64: selftests: Add vgic_dist_reenable
 test
   - 发件人: sashiko-bot@kernel.org
16. **[12-06 14:17]** Re: [PATCH 07/10] KVM: arm64: Synchronize vSGI state when restoring
 GICD_CTLR
   - 发件人: sashiko-bot@kernel.org
17. **[12-06 14:23]** Re: [PATCH 05/10] KVM: arm64: vgic: Queue pending interrupts when
 the distributor is enabled
   - 发件人: sashiko-bot@kernel.org
18. **[12-06 14:25]** Re: [PATCH 10/10] KVM: arm64: selftests: Check SGI delivery after
 VGIC restore
   - 发件人: sashiko-bot@kernel.org
19. **[12-06 16:51]** Re: [PATCH 00/10] KVM: arm64: GICv4.1 vSGI error handling and VGIC state fixes
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 13: [PATCH 0/2] KVM: arm64: Fix stage-2 THP mapping on hosts with 2-level page tables

**📧 邮件数**: 19 | **👥 参与者**: 5 | **📅 开始时间**: Mon, 23 Nov 2026 10:35:03 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:18, 8565 tokens)

#### 📝 邮件列表

1. **[11-23 10:35]** [PATCH 0/2] KVM: arm64: Fix stage-2 THP mapping on hosts with 2-level page tables
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[12-01 08:30]** [PATCH 0/2] KVM: arm64: vgic-v3: Fix redistributor region indices
 above 255
   - 发件人: Raffaele Tranfaglia via B4 Relay <devnull+raffaele.tranfaglia.gmail.com@kernel.org>
3. **[12-01 08:30]** [PATCH 1/2] KVM: arm64: vgic-v3: Don't truncate the redistributor
 region index
   - 发件人: Raffaele Tranfaglia via B4 Relay <devnull+raffaele.tranfaglia.gmail.com@kernel.org>
4. **[12-01 08:30]** [PATCH 2/2] KVM: arm64: selftests: Test redistributor region
 indices above 255
   - 发件人: Raffaele Tranfaglia via B4 Relay <devnull+raffaele.tranfaglia.gmail.com@kernel.org>
5. **[12-01 17:30]** Re: [PATCH 1/2] KVM: arm64: vgic-v3: Don't truncate the redistributor
 region index
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
6. **[12-01 17:32]** Re: [PATCH 2/2] KVM: arm64: selftests: Test redistributor region
 indices above 255
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
7. **[12-04 17:12]** [PATCH 0/2] KVM: arm64: Fix RAS trapping and MTE_frac validation
   - 发件人: Minhang Zhang <sesame_h@qq.com>
8. **[12-04 17:12]** [PATCH 1/2] KVM: arm64: Trap RAS error records whenever the host has RAS
   - 发件人: Minhang Zhang <sesame_h@qq.com>
9. **[12-04 17:12]** [PATCH 2/2] KVM: arm64: Only clamp MTE_frac when the VM has MTE
   - 发件人: Minhang Zhang <sesame_h@qq.com>
10. **[12-04 10:49]** [PATCH 0/2] KVM: arm64: Fix PMU counter overflows for non-protected guests in pKVM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
11. **[12-04 10:49]** [PATCH 1/2] KVM: arm64: Don't copy the PMU registers between the host and hyp vCPU
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
12. **[12-04 10:49]** [PATCH 2/2] KVM: arm64: selftests: Test PMU counter overflow in vpmu_counter_access
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
13. **[12-04 11:06]** Re: [PATCH 2/2] KVM: arm64: selftests: Test PMU counter overflow in
 vpmu_counter_access
   - 发件人: sashiko-bot@kernel.org
14. **[12-04 11:55]** Re: [PATCH 2/2] KVM: arm64: selftests: Test PMU counter overflow in vpmu_counter_access
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
15. **[12-04 15:36]** Re: [PATCH 0/2] KVM: arm64: vgic-v3: Fix redistributor region indices above 255
   - 发件人: Marc Zyngier <maz@kernel.org>
16. **[12-05 17:44]** Re: [PATCH 0/2] KVM: arm64: Fix stage-2 THP mapping on hosts with 2-level page tables
   - 发件人: Marc Zyngier <maz@kernel.org>
17. **[12-06 12:26]** Re: [PATCH 0/2] KVM: arm64: Fix PMU counter overflows for non-protected guests in pKVM
   - 发件人: Marc Zyngier <maz@kernel.org>
18. **[12-06 14:41]** Re: [PATCH 1/2] KVM: arm64: Trap RAS error records whenever the host
 has RAS
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
19. **[12-06 15:18]** Re: [PATCH 2/2] KVM: arm64: Only clamp MTE_frac when the VM has MTE
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 14: [PATCH v4 0/9] KVM: arm64: Fix kvm_reset_vcpu() and SError
 handling for nested virt

**📧 邮件数**: 19 | **👥 参与者**: 4 | **📅 开始时间**: Fri, 04 Dec 2026 11:48:04 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:19, 9490 tokens)

#### 📝 邮件列表

1. **[12-04 11:48]** [PATCH v4 0/9] KVM: arm64: Fix kvm_reset_vcpu() and SError
 handling for nested virt
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-04 11:48]** [PATCH v4 1/9] KVM: arm64: nv: Use a vcpu request to reprogram the
 PMU
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[12-04 11:48]** [PATCH v4 2/9] KVM: arm64: Drop an incomplete MMIO access when
 resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[12-04 11:48]** [PATCH v4 3/9] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1 when
 resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
5. **[12-04 11:48]** [PATCH v4 4/9] KVM: arm64: Discard a pending SError when resetting
 a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
6. **[12-04 11:48]** [PATCH v4 5/9] KVM: arm64: nv: Discard nested SError in
 kvm_reset_vcpu()
   - 发件人: Dan Carpenter <dan@pereq.eu>
7. **[12-04 11:48]** [PATCH v4 6/9] KVM: arm64: nv: Replace a pending SError when
 injecting a new one
   - 发件人: Dan Carpenter <dan@pereq.eu>
8. **[12-04 11:48]** [PATCH v4 7/9] KVM: arm64: nv: Don't deliver a pending SError to
 the wrong guest
   - 发件人: Dan Carpenter <dan@pereq.eu>
9. **[12-04 11:48]** [PATCH v4 8/9] KVM: arm64: nv: Re-inject a stored SError after the
 exit is handled
   - 发件人: Dan Carpenter <dan@pereq.eu>
10. **[12-04 11:48]** [PATCH v4 9/9] KVM: arm64: selftests: Test that a vcpu reset
 clears the vcpu's state
   - 发件人: Dan Carpenter <dan@pereq.eu>
11. **[12-04 09:03]** Re: [PATCH v4 5/9] KVM: arm64: nv: Discard nested SError in
 kvm_reset_vcpu()
   - 发件人: sashiko-bot@kernel.org
12. **[12-04 09:03]** Re: [PATCH v4 4/9] KVM: arm64: Discard a pending SError when
 resetting a vcpu
   - 发件人: sashiko-bot@kernel.org
13. **[12-04 09:17]** Re: [PATCH v4 7/9] KVM: arm64: nv: Don't deliver a pending SError
 to the wrong guest
   - 发件人: sashiko-bot@kernel.org
14. **[12-04 09:20]** Re: [PATCH v4 9/9] KVM: arm64: selftests: Test that a vcpu reset
 clears the vcpu's state
   - 发件人: sashiko-bot@kernel.org
15. **[12-04 09:22]** Re: [PATCH v4 8/9] KVM: arm64: nv: Re-inject a stored SError after
 the exit is handled
   - 发件人: sashiko-bot@kernel.org
16. **[12-04 10:24]** Re: [PATCH v4 2/9] KVM: arm64: Drop an incomplete MMIO access when
 resetting a vcpu
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
17. **[12-04 17:23]** Re: [PATCH v4 8/9] KVM: arm64: nv: Re-inject a stored SError after
 the exit is handled
   - 发件人: Dan Carpenter <dan@pereq.eu>
18. **[12-06 11:47]** Re: [PATCH v4 3/9] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1 when resetting a vcpu
   - 发件人: Marc Zyngier <maz@kernel.org>
19. **[12-06 12:00]** Re: [PATCH v4 4/9] KVM: arm64: Discard a pending SError when resetting a vcpu
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 15: [PATCH 0/4] KVM: arm64: Fixes for guest-only PMU event overflows on Apple Silicon

**📧 邮件数**: 16 | **👥 参与者**: 5 | **📅 开始时间**: Tue,  1 Dec 2026 12:44:58 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:16, 9236 tokens)

#### 📝 邮件列表

1. **[12-01 12:44]** [PATCH 0/4] KVM: arm64: Fixes for guest-only PMU event overflows on Apple Silicon
   - 发件人: Oliver Upton <oupton@kernel.org>
2. **[12-01 12:44]** [PATCH 1/4] KVM: arm64: Track IRQ and FIQ exceptions separately
   - 发件人: Oliver Upton <oupton@kernel.org>
3. **[12-01 12:45]** [PATCH 2/4] perf kvm stat: Add new 'ARM_EXCEPTION_FIQ' exception type
   - 发件人: Oliver Upton <oupton@kernel.org>
4. **[12-01 12:45]** [PATCH 3/4] KVM: arm64: Let the irqchip provide a fixup for FIQs taken to EL2
   - 发件人: Oliver Upton <oupton@kernel.org>
5. **[12-01 12:45]** [PATCH 4/4] irqchip/apple-aic: Work around FIQ storms upon vPMU counter overflow
   - 发件人: Oliver Upton <oupton@kernel.org>
6. **[12-02 13:30]** Re: [PATCH 1/4] KVM: arm64: Track IRQ and FIQ exceptions separately
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[12-02 09:44]** Re: [PATCH 1/4] KVM: arm64: Track IRQ and FIQ exceptions separately
   - 发件人: Oliver Upton <oupton@kernel.org>
8. **[12-04 18:57]** [PATCH 0/4] Fixes for various kvm-arm vulnerabilities
   - 发件人: Paolo Bonzini <pbonzini@redhat.com>
9. **[12-04 18:57]** [PATCH 1/4] KVM: arm64: vgic-its: Bound PINTID during ITE table restore
   - 发件人: Paolo Bonzini <pbonzini@redhat.com>
10. **[12-04 18:57]** [PATCH 2/4] irqchip/gic-v4: Contain VMAPTI vINTID to the expected boundaries
   - 发件人: Paolo Bonzini <pbonzini@redhat.com>
11. **[12-04 18:57]** [PATCH 3/4] KVM: arm64: vgic-its: Add signal checks in scan_its_table()
   - 发件人: Paolo Bonzini <pbonzini@redhat.com>
12. **[12-04 18:57]** [PATCH 4/4] KVM: arm64: vgic: Linearise AP list pruning process
   - 发件人: Paolo Bonzini <pbonzini@redhat.com>
13. **[12-04 18:14]** Re: [PATCH 1/4] KVM: arm64: vgic-its: Bound PINTID during ITE table
 restore
   - 发件人: sashiko-bot@kernel.org
14. **[12-04 18:21]** Re: [PATCH 4/4] KVM: arm64: vgic: Linearise AP list pruning process
   - 发件人: sashiko-bot@kernel.org
15. **[12-04 18:23]** Re: [PATCH 3/4] KVM: arm64: vgic-its: Add signal checks in
 scan_its_table()
   - 发件人: sashiko-bot@kernel.org
16. **[12-05 23:44]** Re: [PATCH 1/4] KVM: arm64: vgic-its: Bound PINTID during ITE table
 restore
   - 发件人: Thomas Gleixner <tglx@kernel.org>

---

### Thread 16: [PATCH v4 0/4] KVM: arm64: nv: VNCR page mapping fixes

**📧 邮件数**: 16 | **👥 参与者**: 4 | **📅 开始时间**: Thu,  3 Dec 2026 10:58:01 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:16, 7997 tokens)

#### 📝 邮件列表

1. **[12-03 10:58]** [PATCH v4 0/4] KVM: arm64: nv: VNCR page mapping fixes
   - 发件人: Jia He <justin.he@arm.com>
2. **[12-03 10:58]** [PATCH v4 1/4] KVM: arm64: nv: Locate the VNCR page in the host page from its PA
   - 发件人: Jia He <justin.he@arm.com>
3. **[12-03 10:58]** [PATCH v4 2/4] KVM: arm64: nv: Inject an SEA when the VNCR walk cannot set the AF
   - 发件人: Jia He <justin.he@arm.com>
4. **[12-03 10:58]** [PATCH v4 3/4] KVM: arm64: selftests: Add a test for VNCR_EL2 translation faults
   - 发件人: Jia He <justin.he@arm.com>
5. **[12-03 10:58]** [PATCH v4 4/4] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Jia He <justin.he@arm.com>
6. **[12-03 11:16]** Re: [PATCH v4 4/4] KVM: arm64: nv: Allow the L1 VNCR page in
 cacheable PFNMAP memory
   - 发件人: sashiko-bot@kernel.org
7. **[12-03 11:16]** Re: [PATCH v4 3/4] KVM: arm64: selftests: Add a test for VNCR_EL2
 translation faults
   - 发件人: sashiko-bot@kernel.org
8. **[12-04 01:46]** RE: [PATCH v4 3/4] KVM: arm64: selftests: Add a test for VNCR_EL2
 translation faults
   - 发件人: Justin He <Justin.He@arm.com>
9. **[12-04 02:59]** RE: [PATCH v4 4/4] KVM: arm64: nv: Allow the L1 VNCR page in
 cacheable PFNMAP memory
   - 发件人: Justin He <Justin.He@arm.com>
10. **[12-04 09:12]** Re: [PATCH v4 3/4] KVM: arm64: selftests: Add a test for VNCR_EL2 translation faults
   - 发件人: Marc Zyngier <maz@kernel.org>
11. **[12-04 09:51]** RE: [PATCH v4 3/4] KVM: arm64: selftests: Add a test for VNCR_EL2
 translation faults
   - 发件人: Justin He <Justin.He@arm.com>
12. **[12-04 10:24]** Re: [PATCH v4 4/4] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Marc Zyngier <maz@kernel.org>
13. **[12-04 11:34]** RE: [PATCH v4 4/4] KVM: arm64: nv: Allow the L1 VNCR page in
 cacheable PFNMAP memory
   - 发件人: Justin He <Justin.He@arm.com>
14. **[12-04 16:31]** Re: [PATCH v4 4/4] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Marc Zyngier <maz@kernel.org>
15. **[12-05 01:32]** RE: [PATCH v4 4/4] KVM: arm64: nv: Allow the L1 VNCR page in
 cacheable PFNMAP memory
   - 发件人: Justin He <Justin.He@arm.com>
16. **[12-05 09:32]** Re: [PATCH v4 4/4] KVM: arm64: nv: Allow the L1 VNCR page in cacheable PFNMAP memory
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 17: [PATCH v4 14/19] liveupdate: Add feature header to struct
	luo_flb_ser

**📧 邮件数**: 16 | **👥 参与者**: 4 | **📅 开始时间**: Sun, 15 Nov 2026 20:34:13 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:5 新:11, 2424 tokens)

#### 📝 邮件列表

1. **[11-15 20:34]** Re: [PATCH v4 14/19] liveupdate: Add feature header to struct
	luo_flb_ser
   - 发件人: Chris Down <chris@chrisdown.name>
2. **[11-26 17:22]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
3. **[11-26 18:03]** Re: [PATCH v4 07/19] kho: vmalloc: Add the feature header
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
4. **[11-26 18:04]** Re: [PATCH v4 08/19] kho: block: Add the feature header to blocks
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
5. **[11-26 18:49]** Re: [PATCH v4 18/19] mm: memfd_luo: Add feature header to struct
 memfd_luo_folio_ser
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
6. **[11-30 14:55]** Re: [PATCH v4 02/19] kho: block: Record the entry size in the block header
   - 发件人: tarunsahu@google.com
7. **[11-30 16:02]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI compatibility
   - 发件人: tarunsahu@google.com
8. **[11-30 16:09]** Re: [PATCH v4 07/19] kho: vmalloc: Add the feature header
   - 发件人: tarunsahu@google.com
9. **[12-02 00:42]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: Samiullah Khawaja <skhawaja@google.com>
10. **[12-02 08:32]** Re: [PATCH v4 08/19] kho: block: Add the feature header to blocks
   - 发件人: tarunsahu@google.com
11. **[12-02 10:00]** Re: [PATCH v4 18/19] mm: memfd_luo: Add feature header to struct memfd_luo_folio_ser
   - 发件人: tarunsahu@google.com
12. **[12-02 11:30]** Re: [PATCH v4 18/19] mm: memfd_luo: Add feature header to struct
 memfd_luo_folio_ser
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
13. **[12-02 11:32]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
14. **[12-02 20:43]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI compatibility
   - 发件人: tarunsahu@google.com
15. **[12-03 11:15]** Re: [PATCH v4 05/19] kho: Add feature header for fine-grained ABI
 compatibility
   - 发件人: Pratyush Yadav <pratyush@kernel.org>
16. **[12-03 18:26]** Re: [PATCH v4 14/19] liveupdate: Add feature header to struct luo_flb_ser
   - 发件人: tarunsahu@google.com

---

### Thread 18: [PATCH v10 00/13] coco: guest: Add a shared-granule allocator for host-shared memory

**📧 邮件数**: 16 | **👥 参与者**: 6 | **📅 开始时间**: Mon, 16 Nov 2026 14:41:23 +0530

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:8 新:8, 2733 tokens)

#### 📝 邮件列表

1. **[11-16 14:41]** [PATCH v10 00/13] coco: guest: Add a shared-granule allocator for host-shared memory
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
2. **[11-16 14:41]** [PATCH v10 02/13] mm: Zero memory during shared memory transitions
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
3. **[11-16 14:41]** [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V (Arm) <aneesh.kumar@kernel.org>
4. **[11-23 11:05]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
5. **[11-24 19:00]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
6. **[11-24 09:46]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>
7. **[11-26 15:52]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
8. **[11-28 22:09]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
9. **[12-01 09:21]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>
10. **[12-01 20:08]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
11. **[12-01 11:25]** Re: [PATCH v10 04/13] irqchip/gic-v3-its: Allocate shared tables
 using CoCo shared memory allocator
   - 发件人: Jason Gunthorpe <jgg@ziepe.ca>
12. **[12-01 21:34]** Re: [PATCH v10 02/13] mm: Zero memory during shared memory transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
13. **[12-01 08:18]** Re: [PATCH v10 02/13] mm: Zero memory during shared memory
 transitions
   - 发件人: Dave Hansen <dave.hansen@intel.com>
14. **[12-01 22:07]** Re: [PATCH v10 02/13] mm: Zero memory during shared memory transitions
   - 发件人: Aneesh Kumar K.V <aneesh.kumar@kernel.org>
15. **[12-01 08:44]** Re: [PATCH v10 02/13] mm: Zero memory during shared memory
 transitions
   - 发件人: Dave Hansen <dave.hansen@intel.com>
16. **[12-02 09:55]** Re: [PATCH v10 02/13] mm: Zero memory during shared memory
 transitions
   - 发件人: Christian Borntraeger <borntraeger@linux.ibm.com>

---

### Thread 19: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()

**📧 邮件数**: 15 | **👥 参与者**: 3 | **📅 开始时间**: Mon, 30 Nov 2026 06:30:39 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:15, 7138 tokens)

#### 📝 邮件列表

1. **[11-30 06:30]** [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Usama Arif <usama.arif@linux.dev>
2. **[11-30 15:26]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Leonardo Bras <leo.bras@arm.com>
3. **[11-30 17:31]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from
 kvm_mmu_cache_min_pages()
   - 发件人: Usama Arif <usama.arif@linux.dev>
4. **[11-30 18:29]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Leonardo Bras <leo.bras@arm.com>
5. **[11-30 20:05]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from
 kvm_mmu_cache_min_pages()
   - 发件人: Usama Arif <usama.arif@linux.dev>
6. **[11-30 20:15]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from
 kvm_mmu_cache_min_pages()
   - 发件人: sashiko-bot@kernel.org
7. **[12-01 12:46]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Leonardo Bras <leo.bras@arm.com>
8. **[12-01 18:19]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Leonardo Bras <leo.bras@arm.com>
9. **[12-02 07:49]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Usama Arif <usama.arif@linux.dev>
10. **[12-02 07:59]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Usama Arif <usama.arif@linux.dev>
11. **[12-02 16:00]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from
 kvm_mmu_cache_min_pages()
   - 发件人: sashiko-bot@kernel.org
12. **[12-02 16:05]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Leonardo Bras <leo.bras@arm.com>
13. **[12-02 17:31]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Leonardo Bras <leo.bras@arm.com>
14. **[12-04 07:05]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Usama Arif <usama.arif@linux.dev>
15. **[12-04 15:15]** Re: [PATCH v2] KVM: arm64: Size the stage-2 memcache from kvm_mmu_cache_min_pages()
   - 发件人: Leonardo Bras <leo.bras@arm.com>

---

### Thread 20: [PATCH 0/3] KVM: arm64: Fixes for a vCPU caught in a disallowed AArch32 mode

**📧 邮件数**: 13 | **👥 参与者**: 4 | **📅 开始时间**: Mon, 30 Nov 2026 14:44:35 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:13, 6264 tokens)

#### 📝 邮件列表

1. **[11-30 14:44]** [PATCH 0/3] KVM: arm64: Fixes for a vCPU caught in a disallowed AArch32 mode
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[11-30 14:44]** [PATCH 1/3] KVM: arm64: Don't call kvm_setup_vcpu() again once a vCPU has run
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
3. **[11-30 14:44]** [PATCH 2/3] KVM: arm64: Reject KVM_RUN on a vCPU that's no longer initialized
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
4. **[11-30 14:44]** [PATCH 3/3] KVM: arm64: Don't run a protected vCPU that was caught in AArch32
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
5. **[11-30 14:55]** Re: [PATCH 2/3] KVM: arm64: Reject KVM_RUN on a vCPU that's no
 longer initialized
   - 发件人: sashiko-bot@kernel.org
6. **[11-30 15:11]** Re: [PATCH 2/3] KVM: arm64: Reject KVM_RUN on a vCPU that's no longer initialized
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
7. **[12-01 15:56]** [PATCH 0/3] Introduce MTE page tagging helper APIs
   - 发件人: =?utf-8?q?Pierre-Cl=C3=A9ment_Tosi?= <ptosi@google.com>
8. **[12-01 15:56]** [PATCH 1/3] arm64: Introduce mte_tag_[clear_]highpage[s]()
   - 发件人: =?utf-8?q?Pierre-Cl=C3=A9ment_Tosi?= <ptosi@google.com>
9. **[12-01 15:56]** [PATCH 2/3] arm64: Introduce mte_tag_[clear_]folio()
   - 发件人: =?utf-8?q?Pierre-Cl=C3=A9ment_Tosi?= <ptosi@google.com>
10. **[12-01 15:56]** [PATCH 3/3] arm64: Remove mte_clear_page_tags()
   - 发件人: =?utf-8?q?Pierre-Cl=C3=A9ment_Tosi?= <ptosi@google.com>
11. **[12-02 14:02]** Re: [PATCH 3/3] KVM: arm64: Don't run a protected vCPU that was caught in AArch32
   - 发件人: Marc Zyngier <maz@kernel.org>
12. **[12-02 14:56]** Re: [PATCH 3/3] KVM: arm64: Don't run a protected vCPU that was
 caught in AArch32
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
13. **[12-02 15:08]** Re: [PATCH 3/3] KVM: arm64: Don't run a protected vCPU that was caught in AArch32
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 21: [PATCH v3 0/9] KVM: arm64: Fix kvm_reset_vcpu() and SError
 handling for nested virt

**📧 邮件数**: 13 | **👥 参与者**: 3 | **📅 开始时间**: Mon, 30 Nov 2026 11:48:12 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:13, 8909 tokens)

#### 📝 邮件列表

1. **[11-30 11:48]** [PATCH v3 0/9] KVM: arm64: Fix kvm_reset_vcpu() and SError
 handling for nested virt
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[11-30 11:48]** [PATCH v3 1/9] KVM: arm64: nv: Use a vcpu request to reprogram the
 PMU
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[11-30 11:48]** [PATCH v3 2/9] KVM: arm64: Drop an incomplete MMIO access when
 resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[11-30 11:48]** [PATCH v3 3/9] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1 when
 resetting a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
5. **[11-30 11:48]** [PATCH v3 4/9] KVM: arm64: Discard a pending SError when resetting
 a vcpu
   - 发件人: Dan Carpenter <dan@pereq.eu>
6. **[11-30 11:48]** [PATCH v3 5/9] KVM: arm64: nv: Discard nested SError in
 kvm_reset_vcpu()
   - 发件人: Dan Carpenter <dan@pereq.eu>
7. **[11-30 11:48]** [PATCH v3 6/9] KVM: arm64: nv: Replace a pending SError when
 injecting a new one
   - 发件人: Dan Carpenter <dan@pereq.eu>
8. **[11-30 11:48]** [PATCH v3 7/9] KVM: arm64: nv: Don't deliver a pending SError to
 the wrong guest
   - 发件人: Dan Carpenter <dan@pereq.eu>
9. **[11-30 11:48]** [PATCH v3 8/9] KVM: arm64: nv: Re-inject a stored SError after the
 exit is handled
   - 发件人: Dan Carpenter <dan@pereq.eu>
10. **[11-30 11:48]** [PATCH v3 9/9] KVM: arm64: selftests: Test that a vcpu reset
 clears the vcpu's state
   - 发件人: Dan Carpenter <dan@pereq.eu>
11. **[11-30 09:06]** Re: [PATCH v3 9/9] KVM: arm64: selftests: Test that a vcpu reset
 clears the vcpu's state
   - 发件人: sashiko-bot@kernel.org
12. **[11-30 14:36]** Re: [PATCH v3 3/9] KVM: arm64: Reset SP_EL1, ELR_EL1 and SPSR_EL1
 when resetting a vcpu
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>
13. **[11-30 14:38]** Re: [PATCH v3 4/9] KVM: arm64: Discard a pending SError when
 resetting a vcpu
   - 发件人: Steffen Eiden <seiden@linux.ibm.com>

---

### Thread 22: [PATCH v2 0/3] st64bv0 support in iommu-sva

**📧 邮件数**: 11 | **👥 参与者**: 4 | **📅 开始时间**: Thu, 26 Nov 2026 16:53:36 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:10, 2219 tokens)

#### 📝 邮件列表

1. **[11-26 16:53]** [PATCH v2 0/3] st64bv0 support in iommu-sva
   - 发件人: Arnd Bergmann <arnd@kernel.org>
2. **[11-30 17:24]** Re: [PATCH v2 1/3] arm64: dynamically enable st64bv0 for SVA
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
3. **[11-30 18:02]** Re: [PATCH v2 2/3] arm64: add HWCAP3_LS64_ACCDATA
   - 发件人: Catalin Marinas <catalin.marinas@arm.com>
4. **[12-02 20:16]** Re: [PATCH v2 1/3] KVM: arm64: Check PGD alignment when creating a
 pVM
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
5. **[12-02 20:26]** Re: [PATCH v2 2/3] KVM: arm64: Align the pKVM selftest VM's stage-2
 PGD
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
6. **[12-02 20:42]** Re: [PATCH v2 3/3] KVM: arm64: Honour the requested IPA size under
 pKVM
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
7. **[12-02 23:32]** Re: [PATCH v2 1/3] arm64: dynamically enable st64bv0 for SVA
   - 发件人: Arnd Bergmann <arnd@arndb.de>
8. **[12-02 23:53]** Re: [PATCH v2 2/3] arm64: add HWCAP3_LS64_ACCDATA
   - 发件人: Arnd Bergmann <arnd@arndb.de>
9. **[12-03 09:49]** Re: [PATCH v2 1/3] KVM: arm64: Check PGD alignment when creating a pVM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
10. **[12-03 09:49]** Re: [PATCH v2 2/3] KVM: arm64: Align the pKVM selftest VM's stage-2 PGD
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
11. **[12-03 09:49]** Re: [PATCH v2 3/3] KVM: arm64: Honour the requested IPA size under pKVM
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 23: [PATCH v3 00/11] KVM: arm64: CCA: Prepare Realm memory management

**📧 邮件数**: 11 | **👥 参与者**: 4 | **📅 开始时间**: Mon, 16 Nov 2026 16:43:46 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:10 新:1, 1888 tokens)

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
11. **[12-01 17:09]** Re: [PATCH v3 01/11] KVM: arm64: guest_memfd: Check mmap support when
 preparing memslot
   - 发件人: Sean Christopherson <seanjc@google.com>

---

### Thread 24: [PATCH v5 0/3] KVM: arm64: nv: VNCR page mapping fixes

**📧 邮件数**: 9 | **👥 参与者**: 4 | **📅 开始时间**: Sat,  5 Dec 2026 10:38:41 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:9, 5655 tokens)

#### 📝 邮件列表

1. **[12-05 10:38]** [PATCH v5 0/3] KVM: arm64: nv: VNCR page mapping fixes
   - 发件人: Jia He <justin.he@arm.com>
2. **[12-05 10:38]** [PATCH v5 1/3] KVM: arm64: nv: Locate the VNCR page in the host page from its PA
   - 发件人: Jia He <justin.he@arm.com>
3. **[12-05 10:38]** [PATCH v5 2/3] KVM: arm64: nv: Inject an SEA when the VNCR walk cannot set the AF
   - 发件人: Jia He <justin.he@arm.com>
4. **[12-05 10:38]** [PATCH v5 3/3] KVM: arm64: selftests: Add a test for VNCR_EL2 translation faults
   - 发件人: Jia He <justin.he@arm.com>
5. **[12-05 10:53]** Re: [PATCH v5 3/3] KVM: arm64: selftests: Add a test for VNCR_EL2
 translation faults
   - 发件人: sashiko-bot@kernel.org
6. **[12-05 11:28]** RE: [PATCH v5 3/3] KVM: arm64: selftests: Add a test for VNCR_EL2
 translation faults
   - 发件人: Justin He <Justin.He@arm.com>
7. **[12-05 11:40]** Re: [PATCH v5 3/3] KVM: arm64: selftests: Add a test for VNCR_EL2 translation faults
   - 发件人: Marc Zyngier <maz@kernel.org>
8. **[12-05 11:48]** RE: [PATCH v5 3/3] KVM: arm64: selftests: Add a test for VNCR_EL2
 translation faults
   - 发件人: Justin He <Justin.He@arm.com>
9. **[12-05 17:43]** Re: [PATCH v5 0/3] KVM: arm64: nv: VNCR page mapping fixes
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 25: [PATCH v3 0/2] KVM: arm64: nv: Fix stale and duplicate guest S2
 tracking entries

**📧 邮件数**: 8 | **👥 参与者**: 4 | **📅 开始时间**: Wed,  2 Dec 2026 00:13:33 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:8, 7987 tokens)

#### 📝 邮件列表

1. **[12-02 00:13]** [PATCH v3 0/2] KVM: arm64: nv: Fix stale and duplicate guest S2
 tracking entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
2. **[12-02 00:13]** [PATCH v3 1/2] KVM: arm64: nv: Remove unmapped guest stage-2 mapping entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
3. **[12-02 00:13]** [PATCH v3 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2 mapping entries
   - 发件人: Colton Lewis <coltonlewis@google.com>
4. **[12-02 00:20]** Re: [PATCH v3 2/2] KVM: arm64: nv: Avoid duplicate guest stage-2
 mapping entries
   - 发件人: sashiko-bot@kernel.org
5. **[12-06 03:11]** [PATCH v3 0/2] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Jia He <justin.he@arm.com>
6. **[12-06 03:11]** [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before first run
   - 发件人: Jia He <justin.he@arm.com>
7. **[12-06 03:11]** [PATCH v3 2/2] KVM: selftests: arm64: Test KVM_PRE_FAULT_MEMORY before first KVM_RUN
   - 发件人: Jia He <justin.he@arm.com>
8. **[12-06 23:54]** Re: [PATCH v3 1/2] KVM: arm64: Don't load hardware vCPU state before
 first run
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>

---

### Thread 26: [PATCH v5 13/15] KVM: arm64: Add HDBSS buffer size ioctl for
 dirty-bitmap mode

**📧 邮件数**: 8 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 3 Dec 2026 12:56:57 +0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:8, 3222 tokens)

#### 📝 邮件列表

1. **[12-03 12:56]** Re: [PATCH v5 13/15] KVM: arm64: Add HDBSS buffer size ioctl for
 dirty-bitmap mode
   - 发件人: Tian Zheng <zhengtian10@huawei.com>
2. **[12-03 16:35]** Re: [PATCH v5 11/15] KVM: arm64: Reserve dirty ring space for the
 HDBSS buffer
   - 发件人: Tian Zheng <zhengtian10@huawei.com>
3. **[12-03 15:44]** Re: [PATCH v5 11/15] KVM: arm64: Reserve dirty ring space for the HDBSS buffer
   - 发件人: Leonardo Bras <leo.bras@arm.com>
4. **[12-03 16:37]** Re: [PATCH v5 13/15] KVM: arm64: Add HDBSS buffer size ioctl for dirty-bitmap mode
   - 发件人: Leonardo Bras <leo.bras@arm.com>
5. **[12-04 18:36]** Re: [PATCH v5 11/15] KVM: arm64: Reserve dirty ring space for the
 HDBSS buffer
   - 发件人: Tian Zheng <zhengtian10@huawei.com>
6. **[12-04 18:57]** Re: [PATCH v5 13/15] KVM: arm64: Add HDBSS buffer size ioctl for
 dirty-bitmap mode
   - 发件人: Tian Zheng <zhengtian10@huawei.com>
7. **[12-04 12:27]** Re: [PATCH v5 11/15] KVM: arm64: Reserve dirty ring space for the HDBSS buffer
   - 发件人: Leonardo Bras <leo.bras@arm.com>
8. **[12-04 12:35]** Re: [PATCH v5 13/15] KVM: arm64: Add HDBSS buffer size ioctl for dirty-bitmap mode
   - 发件人: Leonardo Bras <leo.bras@arm.com>

---

### Thread 27: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV

**📧 邮件数**: 8 | **👥 参与者**: 2 | **📅 开始时间**: Thu, 26 Nov 2026 17:28:29 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:3 新:5, 1117 tokens)

#### 📝 邮件列表

1. **[11-26 17:28]** [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
2. **[11-27 11:58]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Leonardo Bras <leo.bras@arm.com>
3. **[11-27 13:09]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
4. **[11-30 12:03]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Leonardo Bras <leo.bras@arm.com>
5. **[11-30 16:52]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
6. **[12-01 14:30]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Leonardo Bras <leo.bras@arm.com>
7. **[12-01 15:53]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
8. **[12-01 16:02]** Re: [PATCH] KVM: arm64: Top up the mmu memcache on user fault for NV
   - 发件人: Leonardo Bras <leo.bras@arm.com>

---

### Thread 28: [PATCH v4 00/11] KVM: arm64: CCA: Prepare Realm memory management

**📧 邮件数**: 8 | **👥 参与者**: 2 | **📅 开始时间**: Mon, 23 Nov 2026 10:42:20 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:4 新:4, 1160 tokens)

#### 📝 邮件列表

1. **[11-23 10:42]** [PATCH v4 00/11] KVM: arm64: CCA: Prepare Realm memory management
   - 发件人: Steven Price <steven.price@arm.com>
2. **[11-23 10:42]** [PATCH v4 02/11] KVM: arm64: CCA: Introduce Realms
   - 发件人: Steven Price <steven.price@arm.com>
3. **[11-23 10:42]** [PATCH v4 04/11] KVM: arm64: Dispatch stage-2 destruction by VM flavor
   - 发件人: Steven Price <steven.price@arm.com>
4. **[11-23 10:42]** [PATCH v4 08/11] KVM: Allow architectures to reject memslot changes before invalidation
   - 发件人: Steven Price <steven.price@arm.com>
5. **[11-30 08:01]** Re: [PATCH v4 02/11] KVM: arm64: CCA: Introduce Realms
   - 发件人: Fuad Tabba <tabba@google.com>
6. **[11-30 08:30]** Re: [PATCH v4 04/11] KVM: arm64: Dispatch stage-2 destruction by VM flavor
   - 发件人: Fuad Tabba <tabba@google.com>
7. **[11-30 09:05]** Re: [PATCH v4 08/11] KVM: Allow architectures to reject memslot
 changes before invalidation
   - 发件人: Fuad Tabba <tabba@google.com>
8. **[11-30 10:15]** Re: [PATCH v4 08/11] KVM: Allow architectures to reject memslot
 changes before invalidation
   - 发件人: Steven Price <steven.price@arm.com>

---

### Thread 29: [PATCH 7.3.y 0/5] KVM/arm64 stable fixes

**📧 邮件数**: 7 | **👥 参与者**: 2 | **📅 开始时间**: Sat,  5 Dec 2026 10:41:12 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:7, 4920 tokens)

#### 📝 邮件列表

1. **[12-05 10:41]** [PATCH 7.3.y 0/5] KVM/arm64 stable fixes
   - 发件人: Marc Zyngier <maz@kernel.org>
2. **[12-05 10:41]** [PATCH 7.3.y 1/5] KVM: arm64: vgic-its: Stop the VM when handling MOVALL
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-05 10:41]** [PATCH 7.3.y 2/5] KVM: arm64: vgic-its: Bound PINTID during ITE table restore
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-05 10:41]** [PATCH 7.3.y 3/5] irqchip/gic-v4: Contain VMAPTI vINTID to the expected boundaries
   - 发件人: Marc Zyngier <maz@kernel.org>
5. **[12-05 10:41]** [PATCH 7.3.y 4/5] KVM: arm64: vgic-its: Add signal checks in scan_its_table()
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-05 10:41]** [PATCH 7.3.y 5/5] KVM: arm64: vgic: Linearise AP list pruning process
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[12-06 16:23]** Re: [PATCH 7.3.y 0/5] KVM/arm64 stable fixes
   - 发件人: Sasha Levin <sashal@kernel.org>

---

### Thread 30: [PATCH 6.12.y 0/5] KVM/arm64 stable fixes

**📧 邮件数**: 7 | **👥 参与者**: 2 | **📅 开始时间**: Sat,  5 Dec 2026 10:41:26 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:7, 4952 tokens)

#### 📝 邮件列表

1. **[12-05 10:41]** [PATCH 6.12.y 0/5] KVM/arm64 stable fixes
   - 发件人: Marc Zyngier <maz@kernel.org>
2. **[12-05 10:41]** [PATCH 6.12.y 1/5] KVM: arm64: vgic-its: Stop the VM when handling MOVALL
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-05 10:41]** [PATCH 6.12.y 2/5] KVM: arm64: vgic-its: Bound PINTID during ITE table restore
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-05 10:41]** [PATCH 6.12.y 3/5] irqchip/gic-v4: Contain VMAPTI vINTID to the expected boundaries
   - 发件人: Marc Zyngier <maz@kernel.org>
5. **[12-05 10:41]** [PATCH 6.12.y 4/5] KVM: arm64: vgic-its: Add signal checks in scan_its_table()
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-05 10:41]** [PATCH 6.12.y 5/5] KVM: arm64: vgic: Linearise AP list pruning process
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[12-05 11:06]** Re: [PATCH 6.12.y 5/5] KVM: arm64: vgic: Linearise AP list pruning
 process
   - 发件人: sashiko-bot@kernel.org

---

### Thread 31: [PATCH 6.6.y 0/5] KVM/arm64 stable fixes

**📧 邮件数**: 7 | **👥 参与者**: 2 | **📅 开始时间**: Sat,  5 Dec 2026 10:41:33 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:7, 5004 tokens)

#### 📝 邮件列表

1. **[12-05 10:41]** [PATCH 6.6.y 0/5] KVM/arm64 stable fixes
   - 发件人: Marc Zyngier <maz@kernel.org>
2. **[12-05 10:41]** [PATCH 6.6.y 1/5] KVM: arm64: vgic-its: Stop the VM when handling MOVALL
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-05 10:41]** [PATCH 6.6.y 2/5] KVM: arm64: vgic-its: Bound PINTID during ITE table restore
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-05 10:41]** [PATCH 6.6.y 3/5] irqchip/gic-v4: Contain VMAPTI vINTID to the expected boundaries
   - 发件人: Marc Zyngier <maz@kernel.org>
5. **[12-05 10:41]** [PATCH 6.6.y 4/5] KVM: arm64: vgic-its: Add signal checks in scan_its_table()
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-05 10:41]** [PATCH 6.6.y 5/5] KVM: arm64: vgic: Linearise AP list pruning process
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[12-05 10:59]** Re: [PATCH 6.6.y 5/5] KVM: arm64: vgic: Linearise AP list pruning
 process
   - 发件人: sashiko-bot@kernel.org

---

### Thread 32: [PATCH 6.1.y 0/5] KVM/arm64 stable fixes

**📧 邮件数**: 7 | **👥 参与者**: 2 | **📅 开始时间**: Sat,  5 Dec 2026 10:41:39 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:7, 5004 tokens)

#### 📝 邮件列表

1. **[12-05 10:41]** [PATCH 6.1.y 0/5] KVM/arm64 stable fixes
   - 发件人: Marc Zyngier <maz@kernel.org>
2. **[12-05 10:41]** [PATCH 6.1.y 1/5] KVM: arm64: vgic-its: Stop the VM when handling MOVALL
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-05 10:41]** [PATCH 6.1.y 2/5] KVM: arm64: vgic-its: Bound PINTID during ITE table restore
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-05 10:41]** [PATCH 6.1.y 3/5] irqchip/gic-v4: Contain VMAPTI vINTID to the expected boundaries
   - 发件人: Marc Zyngier <maz@kernel.org>
5. **[12-05 10:41]** [PATCH 6.1.y 4/5] KVM: arm64: vgic-its: Add signal checks in scan_its_table()
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-05 10:41]** [PATCH 6.1.y 5/5] KVM: arm64: vgic: Linearise AP list pruning process
   - 发件人: Marc Zyngier <maz@kernel.org>
7. **[12-05 10:55]** Re: [PATCH 6.1.y 5/5] KVM: arm64: vgic: Linearise AP list pruning
 process
   - 发件人: sashiko-bot@kernel.org

---

### Thread 33: [PATCH 0/1] firmware: arm_rmm: Delay RMM activation

**📧 邮件数**: 7 | **👥 参与者**: 4 | **📅 开始时间**: Thu,  3 Dec 2026 19:04:59 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:7, 2045 tokens)

#### 📝 邮件列表

1. **[12-03 19:04]** [PATCH 0/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
2. **[12-03 19:05]** [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
3. **[12-03 19:23]** Re: [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: sashiko-bot@kernel.org
4. **[12-03 22:51]** Re: [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>
5. **[12-04 09:57]** Re: [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Steven Price <steven.price@arm.com>
6. **[12-04 20:25]** Re: [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Kohei Enju <enju.kohei@fujitsu.com>
7. **[12-04 16:14]** Re: [PATCH 1/1] firmware: arm_rmm: Delay RMM activation
   - 发件人: Suzuki K Poulose <suzuki.poulose@arm.com>

---

### Thread 34: [PATCH 6.18.y 0/5] KVM/arm64 stable fixes

**📧 邮件数**: 6 | **👥 参与者**: 1 | **📅 开始时间**: Sat,  5 Dec 2026 10:41:22 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:6, 4799 tokens)

#### 📝 邮件列表

1. **[12-05 10:41]** [PATCH 6.18.y 0/5] KVM/arm64 stable fixes
   - 发件人: Marc Zyngier <maz@kernel.org>
2. **[12-05 10:41]** [PATCH 6.18.y 1/5] KVM: arm64: vgic-its: Stop the VM when handling MOVALL
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[12-05 10:41]** [PATCH 6.18.y 2/5] KVM: arm64: vgic-its: Bound PINTID during ITE table restore
   - 发件人: Marc Zyngier <maz@kernel.org>
4. **[12-05 10:41]** [PATCH 6.18.y 3/5] irqchip/gic-v4: Contain VMAPTI vINTID to the expected boundaries
   - 发件人: Marc Zyngier <maz@kernel.org>
5. **[12-05 10:41]** [PATCH 6.18.y 4/5] KVM: arm64: vgic-its: Add signal checks in scan_its_table()
   - 发件人: Marc Zyngier <maz@kernel.org>
6. **[12-05 10:41]** [PATCH 6.18.y 5/5] KVM: arm64: vgic: Linearise AP list pruning process
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 35: [PATCH v4 0/5] KVM: arm64: nv: Fix AT emulation for nested
 virtualization

**📧 邮件数**: 6 | **👥 参与者**: 1 | **📅 开始时间**: Wed, 02 Dec 2026 13:08:55 +0300

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:6, 6037 tokens)

#### 📝 邮件列表

1. **[12-02 13:08]** [PATCH v4 0/5] KVM: arm64: nv: Fix AT emulation for nested
 virtualization
   - 发件人: Dan Carpenter <dan@pereq.eu>
2. **[12-02 13:08]** [PATCH v4 1/5] KVM: arm64: nv: Fix AT emulation for TCR2_EL1
   - 发件人: Dan Carpenter <dan@pereq.eu>
3. **[12-02 13:08]** [PATCH v4 2/5] KVM: arm64: Load no-access permissions when S1PIE
 or S1POE is hidden
   - 发件人: Dan Carpenter <dan@pereq.eu>
4. **[12-02 13:08]** [PATCH v4 3/5] KVM: arm64: nv: Update the shadow MMU's VMID for AT
 emulation
   - 发件人: Dan Carpenter <dan@pereq.eu>
5. **[12-02 13:08]** [PATCH v4 4/5] KVM: arm64: nv: Check ->last_vcpu_ran in
 __kvm_at_s1e01_fast()
   - 发件人: Dan Carpenter <dan@pereq.eu>
6. **[12-02 13:09]** [PATCH v4 5/5] KVM: arm64: nv: Check for pending unmaps in AT fast
 path
   - 发件人: Dan Carpenter <dan@pereq.eu>

---

### Thread 36: [PATCH v2 00/20] KVM: arm64: Support debug, SVE, MOPS, PIE/POE, FPMR and more in protected VMs

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Wed, 25 Nov 2026 15:38:51 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:3, 1536 tokens)

#### 📝 邮件列表

1. **[11-25 15:38]** [PATCH v2 00/20] KVM: arm64: Support debug, SVE, MOPS, PIE/POE, FPMR and more in protected VMs
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
2. **[11-25 15:38]** [PATCH v2 01/20] KVM: arm64: Only allow ptrauth for a pVM on a system with full ptrauth
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
3. **[12-03 11:47]** Re: [PATCH v2 01/20] KVM: arm64: Only allow ptrauth for a pVM on a
 system with full ptrauth
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
4. **[12-03 13:26]** Re: [PATCH v2 01/20] KVM: arm64: Only allow ptrauth for a pVM on a
 system with full ptrauth
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
5. **[12-03 11:17]** Re: [PATCH v2 00/20] KVM: arm64: Support debug, SVE, MOPS, PIE/POE, FPMR and more in protected VMs
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 37: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 26 Nov 2026 01:42:04 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:3 新:2, 846 tokens)

#### 📝 邮件列表

1. **[11-26 01:42]** [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: Brad Fitzpatrick via B4 Relay <devnull+bradfitz.tailscale.com@kernel.org>
2. **[11-26 08:45]** Re: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[11-26 15:15]** Re: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: Brad Fitzpatrick <bradfitz@tailscale.com>
4. **[12-01 21:27]** Re: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: Brad Fitzpatrick <bradfitz@tailscale.com>
5. **[12-02 09:03]** Re: [PATCH] KVM: arm64: GICv3: Keep active LPIs in the LRs
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 38: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock

**📧 邮件数**: 5 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 27 Nov 2026 21:27:43 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:3, 694 tokens)

#### 📝 邮件列表

1. **[11-27 21:27]** [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
2. **[11-28 09:34]** Re: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[11-30 09:26]** Re: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
4. **[11-30 11:15]** Re: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Marc Zyngier <maz@kernel.org>
5. **[11-30 14:33]** Re: [PATCH v1] KVM: arm64: Use CNTPCT_EL0 for hyp trace clock
   - 发件人: Vincent Donnefort <vdonnefort@google.com>

---

### Thread 39: [PATCH] KVM: arm64: selftests: Pin vpmu_counter_access to one CPU

**📧 邮件数**: 4 | **👥 参与者**: 4 | **📅 开始时间**: Wed, 25 Nov 2026 15:36:03 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:3, 495 tokens)

#### 📝 邮件列表

1. **[11-25 15:36]** [PATCH] KVM: arm64: selftests: Pin vpmu_counter_access to one CPU
   - 发件人: James Clark <james.clark@linaro.org>
2. **[12-04 12:20]** Re: [PATCH] KVM: arm64: selftests: Pin vpmu_counter_access to one CPU
   - 发件人: Leo Yan <leo.yan@arm.com>
3. **[12-04 13:10]** Re: [PATCH] KVM: arm64: selftests: Pin vpmu_counter_access to one CPU
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
4. **[12-06 12:26]** Re: [PATCH] KVM: arm64: selftests: Pin vpmu_counter_access to one CPU
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 40: [PATCH] KVM: arm64: vgic-v3: Use the minimal BPR for the emulated
 active priority

**📧 邮件数**: 4 | **👥 参与者**: 4 | **📅 开始时间**: Fri, 04 Dec 2026 17:19:17 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:4, 1296 tokens)

#### 📝 邮件列表

1. **[12-04 17:19]** [PATCH] KVM: arm64: vgic-v3: Use the minimal BPR for the emulated
 active priority
   - 发件人: Xuheng Li via B4 Relay <devnull+xuheng.cs.columbia.edu@kernel.org>
2. **[12-04 17:32]** Re: [PATCH] KVM: arm64: vgic-v3: Use the minimal BPR for the
 emulated active priority
   - 发件人: sashiko-bot@kernel.org
3. **[12-04 12:44]** Re: [PATCH] KVM: arm64: vgic-v3: Use the minimal BPR for the emulated
 active priority
   - 发件人: Xuheng Li <xuheng@cs.columbia.edu>
4. **[12-05 09:29]** Re: [PATCH] KVM: arm64: vgic-v3: Use the minimal BPR for the emulated active priority
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 41: [PATCH] tracing: Fix simple_ring_buffer writer moving onto the reader page

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Fri,  4 Dec 2026 17:46:08 +0100

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 3646 tokens)

#### 📝 邮件列表

1. **[12-04 17:46]** [PATCH] tracing: Fix simple_ring_buffer writer moving onto the reader page
   - 发件人: Andrea Parri <parri.andrea@gmail.com>
2. **[12-04 17:56]** Re: [PATCH] tracing: Fix simple_ring_buffer writer moving onto the
 reader page
   - 发件人: Vincent Donnefort <vdonnefort@google.com>
3. **[12-04 19:10]** Re: [PATCH] tracing: Fix simple_ring_buffer writer moving onto the reader page
   - 发件人: Andrea Parri <parri.andrea@gmail.com>

---

### Thread 42: [PATCH] KVM: arm64: Handle trapped reads of SCTLR2_EL2

**📧 邮件数**: 3 | **👥 参与者**: 3 | **📅 开始时间**: Sat, 28 Nov 2026 21:33:52 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:2, 394 tokens)

#### 📝 邮件列表

1. **[11-28 21:33]** [PATCH] KVM: arm64: Handle trapped reads of SCTLR2_EL2
   - 发件人: Mark Brown <broonie@kernel.org>
2. **[11-30 07:07]** Re: [PATCH] KVM: arm64: Handle trapped reads of SCTLR2_EL2
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>
3. **[12-04 15:36]** Re: [PATCH] KVM: arm64: Handle trapped reads of SCTLR2_EL2
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 43: [PATCH v2] KVM: arm64: Do not free split_page_cache in kvm_arch_flush_shadow_all()

**📧 邮件数**: 3 | **👥 参与者**: 3 | **📅 开始时间**: Mon, 30 Nov 2026 14:16:38 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 1480 tokens)

#### 📝 邮件列表

1. **[11-30 14:16]** [PATCH v2] KVM: arm64: Do not free split_page_cache in kvm_arch_flush_shadow_all()
   - 发件人: Aashish Sharma <aashish@aashishsharma.net>
2. **[12-01 08:57]** Re: [PATCH v2] KVM: arm64: Do not free split_page_cache in
 kvm_arch_flush_shadow_all()
   - 发件人: Wei-Lin Chang <weilin.chang@arm.com>
3. **[12-04 15:36]** Re: [PATCH v2] KVM: arm64: Do not free split_page_cache in kvm_arch_flush_shadow_all()
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 44: [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache on
 user fault

**📧 邮件数**: 3 | **👥 参与者**: 3 | **📅 开始时间**: Thu, 03 Dec 2026 18:45:24 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:3, 1387 tokens)

#### 📝 邮件列表

1. **[12-03 18:45]** [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache on
 user fault
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
2. **[12-04 13:39]** Re: [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache on user fault
   - 发件人: Leonardo Bras <leo.bras@arm.com>
3. **[12-04 14:22]** Re: [PATCH v2] KVM: arm64: Unconditionally top up the mmu memcache on
 user fault
   - 发件人: Usama Arif <usama.arif@linux.dev>

---

### Thread 45: [PATCH v4 0/1] KVM: arm64: Resume stage-2 range walks where they stopped

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Wed, 18 Nov 2026 10:16:47 +0500

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:1, 489 tokens)

#### 📝 邮件列表

1. **[11-18 10:16]** [PATCH v4 0/1] KVM: arm64: Resume stage-2 range walks where they stopped
   - 发件人: Haseeb Ashraf <haseebashraf091@gmail.com>
2. **[11-18 10:16]** [PATCH v4] KVM: arm64: Resume stage-2 range walks where they stopped
   - 发件人: Haseeb Ashraf <haseebashraf091@gmail.com>
3. **[12-02 16:59]** Re: [PATCH v4] KVM: arm64: Resume stage-2 range walks where they
 stopped
   - 发件人: Vincent Donnefort <vdonnefort@google.com>

---

### Thread 46: [PATCH 6.6.y] KVM: arm64: vgic-v3: take an LPI reference in
 vgic_v3_save_pending_tables

**📧 邮件数**: 3 | **👥 参与者**: 3 | **📅 开始时间**: Sat, 28 Nov 2026 18:28:30 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:2, 655 tokens)

#### 📝 邮件列表

1. **[11-28 18:28]** [PATCH 6.6.y] KVM: arm64: vgic-v3: take an LPI reference in
 vgic_v3_save_pending_tables
   - 发件人: Dickson Wu via B4 Relay <devnull+dickson.wu.certik.com@kernel.org>
2. **[11-30 17:30]** Re: [PATCH 6.6.y] KVM: arm64: vgic-v3: take an LPI reference in vgic_v3_save_pending_tables
   - 发件人: Marc Zyngier <maz@kernel.org>
3. **[11-30 10:49]** Re: [PATCH 6.6.y] KVM: arm64: vgic-v3: take an LPI reference in vgic_v3_save_pending_tables
   - 发件人: Dickson Wu <dickson.wu@certik.com>

---

### Thread 47: [PATCH v2] KVM: arm64: pkvm: Roll back only the caller's own
 CPU_ON

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Sun, 06 Dec 2026 18:15:47 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 4328 tokens)

#### 📝 邮件列表

1. **[12-06 18:15]** [PATCH v2] KVM: arm64: pkvm: Roll back only the caller's own
 CPU_ON
   - 发件人: Xuheng Li via B4 Relay <devnull+xuheng.cs.columbia.edu@kernel.org>
2. **[12-06 18:39]** Re: [PATCH v2] KVM: arm64: pkvm: Roll back only the caller's own CPU_ON
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 48: [PATCH] KVM: arm64: pkvm: Roll back only the caller's own CPU_ON

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 04 Dec 2026 20:08:27 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 4243 tokens)

#### 📝 邮件列表

1. **[12-04 20:08]** [PATCH] KVM: arm64: pkvm: Roll back only the caller's own CPU_ON
   - 发件人: Xuheng Li via B4 Relay <devnull+xuheng.cs.columbia.edu@kernel.org>
2. **[12-06 14:18]** Re: [PATCH] KVM: arm64: pkvm: Roll back only the caller's own CPU_ON
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

### Thread 49: [PATCH] KVM: arm64: Give AArch32 guests' CLIDR reads the vCPU's CLIDR_EL1

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Tue,  1 Dec 2026 22:50:16 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:2, 980 tokens)

#### 📝 邮件列表

1. **[12-01 22:50]** [PATCH] KVM: arm64: Give AArch32 guests' CLIDR reads the vCPU's CLIDR_EL1
   - 发件人: Ben Avison <bavison@riscosopen.org>
2. **[12-04 15:36]** Re: [PATCH] KVM: arm64: Give AArch32 guests' CLIDR reads the vCPU's CLIDR_EL1
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 50: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size

**📧 邮件数**: 2 | **👥 参与者**: 1 | **📅 开始时间**: Mon, 23 Nov 2026 18:23:12 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 326 tokens)

#### 📝 邮件列表

1. **[11-23 18:23]** [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Marc Zyngier <maz@kernel.org>
2. **[12-04 15:36]** Re: [PATCH] KVM: arm64: nv: Upgrade sub-page TTL hint to maximum size
   - 发件人: Marc Zyngier <maz@kernel.org>

---

### Thread 51: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts

**📧 邮件数**: 2 | **👥 参与者**: 1 | **📅 开始时间**: Fri, 27 Nov 2026 14:28:32 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 311 tokens)

#### 📝 邮件列表

1. **[11-27 14:28]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Usama Arif <usama.arif@linux.dev>
2. **[11-30 06:21]** Re: [PATCH] KVM: arm64: Reduce the stage-2 page cache on 64 KiB hosts
   - 发件人: Usama Arif <usama.arif@linux.dev>

---

### Thread 52: [PATCH v3] KVM: arm64: pkvm: Roll back only the caller's own
 CPU_ON

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Sun, 06 Dec 2026 21:06:31 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 3571 tokens)

#### 📝 邮件列表

1. **[12-06 21:06]** [PATCH v3] KVM: arm64: pkvm: Roll back only the caller's own
 CPU_ON
   - 发件人: Xuheng Li via B4 Relay <devnull+xuheng.cs.columbia.edu@kernel.org>

---

### Thread 53: [PATCH v2 0/5] KVM: arm64: pkvm: Extend hypervisor entering tracing reasons

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Thu,  3 Dec 2026 11:17:10 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 267 tokens)

#### 📝 邮件列表

1. **[12-03 11:17]** Re: [PATCH v2 0/5] KVM: arm64: pkvm: Extend hypervisor entering tracing reasons
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 54: [PATCH v10 0/3] KVM: selftests: arm64: Improve diagnostics from set_id_regs

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Thu,  3 Dec 2026 11:17:08 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 215 tokens)

#### 📝 邮件列表

1. **[12-03 11:17]** Re: [PATCH v10 0/3] KVM: selftests: arm64: Improve diagnostics from set_id_regs
   - 发件人: Oliver Upton <oupton@kernel.org>

---

### Thread 55: [PATCH v2] KVM: arm64: gic-v5: Limit IRS_IDR2.ID_BITS to 16 bits

**📧 邮件数**: 1 | **👥 参与者**: 1 | **📅 开始时间**: Wed,  2 Dec 2026 10:05:59 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:1, 640 tokens)

#### 📝 邮件列表

1. **[12-02 10:05]** [PATCH v2] KVM: arm64: gic-v5: Limit IRS_IDR2.ID_BITS to 16 bits
   - 发件人: Fuad Tabba <fuad.tabba@linux.dev>

---

## 📌 RFC

共 5 个 thread

---

### Thread 1: [RFC PATCH v2 21/43] arm64: Test PAGE_SIZE instead of CONFIG_ARM64_*K_PAGES

**📧 邮件数**: 13 | **👥 参与者**: 2 | **📅 开始时间**: Tue,  1 Dec 2026 01:51:53 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:0 新:13, 28211 tokens)

#### 📝 邮件列表

1. **[12-01 01:51]** [RFC PATCH v2 21/43] arm64: Test PAGE_SIZE instead of CONFIG_ARM64_*K_PAGES
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
2. **[12-01 01:51]** [RFC PATCH v2 22/43] arm64: Align image sections to PAGE_SIZE_MAX
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
3. **[12-01 01:51]** [RFC PATCH v2 26/43] arm64: Convert KVM and hugetlb size switches to if/else
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
4. **[12-01 01:52]** [RFC PATCH v2 29/43] arm64: Look up the page size at runtime in assembly code
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
5. **[12-01 01:52]** [RFC PATCH v2 30/43] arm64: Support runtime folding of the pmd level
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
6. **[12-01 01:52]** [RFC PATCH v2 33/43] arm64: Determine THREAD_SIZE at boot time
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
7. **[12-01 01:52]** [RFC PATCH v2 36/43] arm64: Convert remaining page-size switches to if/else
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
8. **[12-01 01:52]** [RFC PATCH v2 40/43] arm64: Size kasan and pKVM stacktrace arrays for PAGE_SIZE_MAX
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
9. **[12-01 01:52]** [RFC PATCH v2 43/43] arm64: Enable boot-time page size selection
   - 发件人: Eric Curtin <ericcurtin17@gmail.com>
10. **[12-02 02:34]** Re: [RFC PATCH v2 26/43] arm64: Convert KVM and hugetlb size
 switches to if/else
   - 发件人: sashiko-bot@kernel.org
11. **[12-02 02:34]** Re: [RFC PATCH v2 30/43] arm64: Support runtime folding of the pmd
 level
   - 发件人: sashiko-bot@kernel.org
12. **[12-02 02:34]** Re: [RFC PATCH v2 36/43] arm64: Convert remaining page-size
 switches to if/else
   - 发件人: sashiko-bot@kernel.org
13. **[12-02 02:34]** Re: [RFC PATCH v2 43/43] arm64: Enable boot-time page size
 selection
   - 发件人: sashiko-bot@kernel.org

---

### Thread 2: [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for user and
 kernel space

**📧 邮件数**: 5 | **👥 参与者**: 3 | **📅 开始时间**: Tue, 24 Nov 2026 22:14:53 -0800

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:3, 5802 tokens)

#### 📝 邮件列表

1. **[11-24 22:14]** [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for user and
 kernel space
   - 发件人: Ian Rogers <irogers@google.com>
2. **[11-24 22:15]** [RFC PATCH v2 11/30] x86: Add DWARF CFI annotations to entry, ftrace,
 frame, and rethook
   - 发件人: Ian Rogers <irogers@google.com>
3. **[11-30 07:25]** [syzbot ci] Re: unwind: Minimal DWARF CFI unwinding for user and
 kernel space
   - 发件人: syzbot ci <syzbot+ci03d055af6dd4e81e@syzkaller.appspotmail.com>
4. **[12-02 14:38]** Re: [RFC PATCH v2 00/30] unwind: Minimal DWARF CFI unwinding for
 user and kernel space
   - 发件人: Peter Zijlstra <peterz@infradead.org>
5. **[12-02 14:40]** Re: [RFC PATCH v2 11/30] x86: Add DWARF CFI annotations to entry,
 ftrace, frame, and rethook
   - 发件人: Peter Zijlstra <peterz@infradead.org>

---

### Thread 3: [RFC PATCH v7 13/28] KVM: arm64: Add SPE VCPU device attribute
 to set the SPE device

**📧 邮件数**: 4 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 27 Nov 2026 15:10:28 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:3, 1285 tokens)

#### 📝 邮件列表

1. **[11-27 15:10]** Re: [RFC PATCH v7 13/28] KVM: arm64: Add SPE VCPU device attribute
 to set the SPE device
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>
2. **[12-01 17:36]** Re: [RFC PATCH v7 13/28] KVM: arm64: Add SPE VCPU device attribute
 to set the SPE device
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>
3. **[12-04 18:14]** Re: [RFC PATCH v7 13/28] KVM: arm64: Add SPE VCPU device attribute
 to set the SPE device
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
4. **[12-04 18:21]** Re: [RFC PATCH v7 13/28] KVM: arm64: Add SPE VCPU device attribute
 to set the SPE device
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>

---

### Thread 4: [RFC PATCH v7 00/28] KVM: arm64: Add Statistical Profiling
 Extension (SPE) support

**📧 邮件数**: 3 | **👥 参与者**: 2 | **📅 开始时间**: Mon, 16 Nov 2026 17:51:25 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:2 新:1, 1466 tokens)

#### 📝 邮件列表

1. **[11-16 17:51]** Re: [RFC PATCH v7 00/28] KVM: arm64: Add Statistical Profiling
 Extension (SPE) support
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>
2. **[11-19 15:24]** Re: [RFC PATCH v7 00/28] KVM: arm64: Add Statistical Profiling
 Extension (SPE) support
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>
3. **[12-04 17:00]** Re: [RFC PATCH v7 00/28] KVM: arm64: Add Statistical Profiling
 Extension (SPE) support
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>

---

### Thread 5: [RFC PATCH v7 12/28] KVM: arm64: Add SPE VCPU device attribute
 to set the interrupt number

**📧 邮件数**: 2 | **👥 参与者**: 2 | **📅 开始时间**: Fri, 27 Nov 2026 15:06:45 +0000

#### 🤖 AI 总结

[AI 总结失败: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}]
策略: 完整 thread (历史:1 新:1, 479 tokens)

#### 📝 邮件列表

1. **[11-27 15:06]** Re: [RFC PATCH v7 12/28] KVM: arm64: Add SPE VCPU device attribute
 to set the interrupt number
   - 发件人: Alexandru Elisei <alexandru.elisei@arm.com>
2. **[12-04 18:33]** Re: [RFC PATCH v7 12/28] KVM: arm64: Add SPE VCPU device attribute
 to set the interrupt number
   - 发件人: Lorenzo Stoakes (ARM) <ljs@kernel.org>

---

