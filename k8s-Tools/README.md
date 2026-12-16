What the Document Covers

Every command is explained at three levels:

What it does — the mechanical action Why it's needed — the reason Kubernetes requires it What breaks without it — so you understand the consequences

The Key Concepts Explained in the Doc

Step			            What You Were Doing		            Why

Disable swap		      swapoff -a			                  Kubernetes memory scheduling breaks with swap

Kernel modules		    modprobe overlay br_netfilter	    containerd needs overlay, networking needs br_netfilter

Sysctl params		      ip_forward=1 etc		              Pods can't route traffic between nodes without it

containerd		        SystemdCgroup=true		            Prevents cgroup conflicts with systemd

Pin versions		      apt-mark hold			                Prevents accidental upgrades breaking the cluster

storage provisioner	  local-path			                  kubeadm has no default storage class

Flannel CNI		        kube-flannel.yml		              Pods can't communicate without a network plugin
