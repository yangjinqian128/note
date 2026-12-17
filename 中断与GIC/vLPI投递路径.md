
vLPI有3种投递路径

```
                    ┌─────────────────────────────────────────┐
                    │           一次 vLPI 的投递路径            │
                    └─────────────────────────────────────────┘
  路径① guest 自注入:guest 的 ITS INT 命令
        guest 写 GITS_CWRITER → KVM 解析命令 → vgic_its_trigger_msi()

  路径② 宿主软件注入(本文主角):
        (a) QEMU 调 KVM_SIGNAL_MSI ioctl      ┐
        (b) irqfd 路由注入(KVM_IRQ_ROUTING_MSI)┤→ kvm_set_msi()
                                              ┘   → vgic_its_inject_msi()
                                                      ├─ 先查翻译缓存(本文问题所在)
                                                      └─ 未命中则全量解析 → vgic_its_trigger_msi()

  路径③ GICv4 直排:设备写物理 ITS 门铃 → 物理 ITS 直接投递进 vPE,
        全程不经 KVM 软件
```

1、guest自注入

TODO...

2、VMM注入

接口调用路径：

```
QEMU: KVM_SIGNAL_MSI ioctl   
        │                         
        ▼                       
virt/kvm/kvm_main.c:5489      
  case KVM_SIGNAL_MSI         
        │                        
        ▼                    
virt/kvm/irqchip.c:47           
  kvm_send_userspace_msi()     
        │ 
  kvm_set_msi() 
```

```c
int vgic_its_inject_msi(struct kvm *kvm, struct kvm_msi *msi)
{
	...
	/* 第一步:先试缓存 */
	if (!vgic_its_inject_cached_translation(kvm, msi))   /* OLK vgic-its.c:982 */
		return 1;          /* 命中,已投递,成功返回 */

	/* 第二步:未命中,走全量解析 */
	its = vgic_msi_to_its(kvm, msi);
	...
	mutex_lock(&its->its_lock);
	ret = vgic_its_trigger_msi(kvm, its, msi->devid, msi->data);
	mutex_unlock(&its->its_lock);
	...
}
```

```
              vgic_its_inject_msi()
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
 inject_cached_translation    vgic_its_trigger_msi
 (命中缓存,无 its_lock)        (拿 its_lock,全量解析)
        │                             │
        ▼                             ▼
 irq->pending_latch = true    if (irq->hw) → 转物理 GIC
        │                     否则 → pending_latch = true
        ▼
 vgic_queue_irq_unlock()
```

缓存在kvm_vgic_v4_set_forwarding建立映射时保存的。

3、设备直通注入

TODO...