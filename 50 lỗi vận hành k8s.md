KUBERNETES OPERATIONS CHECKLIST – 50 COMMON ISSUES & FIX GUIDE
Version: DevOps Edition (7 pages)

TABLE OF CONTENTS
1. Introduction
2. Pod-Level Issues
3. Networking Issues
4. Storage Issues
5. Control Plane Issues
6. Node Issues
7. Config & RBAC Issues
8. 5 Cluster-Killer Scenarios
9. Troubleshooting Flowchart
10. Quick Commands


POD-LEVEL ISSUES (12 lỗi)

1. ImagePullBackOff — sai image tag hoặc secret registry
2. CrashLoopBackOff — app lỗi hoặc thiếu env
3. OOMKilled — memory limit thấp hoặc node thiếu RAM
4. CPU throttling — request CPU thấp 
5. Readiness probe fail — healthcheck sai
6. Liveness probe fail — probe strict
7. Pod Pending (thiếu CPU/RAM)
8. Pod Pending (nodeSelector/taint sai)
9. Init container fail
10. Pod stuck Terminating (finalizer)
11. Pod Evicted (Memory/DiskPressure)
12. Resource request/limit sai

NETWORKING ISSUES (12 lỗi)

13. CoreDNS timeout / overload
14. CNI plugin crash (Calico/Cilium/Flannel)
15. Hết IP trong Pod CIDR
16. conntrack table full → packet drop
17. NAT port exhaustion
18. NetworkPolicy chặn sai
19. MTU mismatch
20. kube-proxy iptables lỗi
21. Node network down
22. ClusterIP DNS resolve lỗi
23. Ingress 404 / 502
24. LoadBalancer không allocate IP


STORAGE ISSUES (8 lỗi)

25. PVC Pending — StorageClass sai
26. Volume attach/detach fail
27. RWO volume mount nhiều Pod
28. DiskPressure → node bị evict pod
29. IOPS không đủ → app chậm
30. Permission denied (fsGroup)
31. CSI plugin crash
32. Provisioning storage chậm


CONTROL PLANE ISSUES (8 lỗi)

33. kube-apiserver overload
34. etcd high latency
35. etcd quota exceeded
36. controller-manager crash
37. scheduler không assign pod
38. certificates expired
39. kubelet certificate renew fail
40. CA mismatch (node join fail)


NODE ISSUES (5 lỗi)

41. Node NotReady
42. kubelet hung / crash
43. Node cordon/drain nhầm
44. Kernel panic
45. Clock drift (NTP không đồng bộ)


CONFIG & RBAC ISSUES (5 lỗi)

46. ConfigMap sai → app fail
47. Secret sai → pod không start
48. Env variables missing
49. API deprecated (v1beta1…)
50. RBAC deny (forbidden)


5 CLUSTER-KILLER SCENARIOS

1. Rollback sai GitOps → xóa nhầm resource
2. Xóa namespace có finalizer → stuck mãi
3. Scale xuống 0 nhầm service
4. Kéo image lớn → node hết disk
5. Restart nhầm kube-proxy/CNI → mất mạng toàn cluster

TROUBLESHOOTING FLOWCHART

[ Sự cố xảy ra ]
        |
        v
[ Pod lỗi? ]
        |-- yes --> kubectl describe / logs
        |
        |-- no -->
        v
[ Node NotReady? ]
        |-- yes --> check kubelet, dmesg
        |
        |-- no -->
        v
[ Network lỗi? DNS/CNI ]
        |-- yes --> check CoreDNS, CNI plugin
        |
        |-- no -->
        v
[ Storage lỗi? PVC/PV ]
        |
        v
[ Kiểm tra Control Plane ]

QUICK COMMANDS

kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe pod <name>
kubectl logs <pod> -c <container>
kubectl top pod
kubectl top node
kubectl get pvc,pv
kubectl exec -it <pod> -- nslookup
kubectl get nodes -o wide
journalctl -u kubelet
dmesg | tail -50


CÁC KHÁI NIỆM LIÊN QUAN
cgroup (control group) là tính năng của Linux Kernel dùng để giám sát, quản lý Tài nguyên

| Tài nguyên              | Tác dụng                        |
| ----------------------- | ------------------------------- |
| **CPU**                 | limit, throttle container       |
| **Memory**              | kill khi vượt limit (OOMKilled) |
| **I/O (blkio)**         | giới hạn tốc độ đọc/ghi         |
| **PIDs**                | giới hạn số process             |
| **Network (cgroup v2)** | giới hạn băng thông             |
| **HugePages**           | giới hạn vùng nhớ cấp cao       |








