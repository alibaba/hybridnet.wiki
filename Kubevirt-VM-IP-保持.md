通过开启 `VMIPRetain` 的 feature gate，hybridnet 会自动支持 Kubevirt 生产虚拟机的 IP 保持，也就是说虚拟机的 IP 地址在虚拟机的生命周期内不会随着 pod 重建而变化：

```
helm upgrade hybridnet hybridnet/hybridnet -n kube-system --set vmIPRetain=true --reuse-values
```