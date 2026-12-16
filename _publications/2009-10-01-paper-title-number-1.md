---
title: "Federated Learning over Wireless Networks: Convergence Analysis and Resource Allocation"
collection: publications
permalink: /publication/2010-10-01-paper-title-number-2
excerpt: 'Federated Learning over Wireless Networks: Convergence Analysis and Resource Allocation.'
date: 2020-11-17
venue: 'IEEE/ACM Transactions on Networking'
paperurl: 'https://ieeexplore.ieee.org/document/9261995'
citation: 'Canh T. Dinh, Nguyen H. Tran, Minh N. H. Nguyen, Choong Seon Hong, Wei Bao, Albert Y. Zomaya, and Vincent Gramoli, (2020). &quot;Federated Learning over Wireless Networks: Convergence Analysis and Resource Allocation.&quot; <i>IEEE/ACM Transactions on Networking</i>.'
---
There is an increasing interest in a fast-growing machine learning technique called Federated Learning (FL), in which the model training is distributed over mobile user equipment (UEs), exploiting UEs' local computation and training data. Despite its advantages such as preserving data privacy, FL still has challenges of heterogeneity across UEs' data and physical resources. To address these challenges, we first propose FEDL, a FL algorithm which can handle heterogeneous UE data without further assumptions except strongly convex and smooth loss functions. We provide a convergence rate characterizing the trade-off between local computation rounds of each UE to update its local model and global communication rounds to update the FL global model. We then employ FEDL in wireless networks as a resource allocation optimization problem that captures the trade-off between FEDL convergence wall clock time and energy consumption of UEs with heterogeneous computing and power resources. Even though the wireless resource allocation problem of FEDL is non-convex, we exploit this problem's structure to decompose it into three sub-problems and analyze their closed-form solutions as well as insights into problem design. Finally, we empirically evaluate the convergence of FEDL with PyTorch experiments, and provide extensive numerical results for the wireless resource allocation sub-problems. Experimental results show that FEDL outperforms the vanilla FedAvg algorithm in terms of convergence rate and test accuracy in various settings.

[Download paper here](https://ieeexplore.ieee.org/document/9261995)

Recommended citation: 'Canh T. Dinh, Nguyen H. Tran, Minh N. H. Nguyen, Choong Seon Hong, Wei Bao, Albert Y. Zomaya, and Vincent Gramoli. "Federated Learning over Wireless Networks: Convergence Analysis and Resource Allocation." <i>IEEE/ACM Transactions on Networking</i>.

