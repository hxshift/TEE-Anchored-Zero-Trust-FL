# TEE-Anchored-Zero-Trust-FL
TEE-Anchored-Zero-Trust-FL

This repository contains the implementation and experimental evaluation of a Trusted Execution Environment (TEE) anchored Federated Learning framework integrated with an HVL tree-based trust mechanism. The project explores how secure aggregation, hierarchical trust validation, and decentralized learning can work together in hostile or partially malicious environments.

The core idea behind this work is not just improving model accuracy, but understanding the balance between privacy, trust, robustness, and communication efficiency in real-world federated systems. The HVL trust tree is used to interpret client behavior over multiple communication rounds, helping distinguish reliable participants from potentially malicious or unstable ones.

When interpreting the results, higher trust consistency across rounds generally indicates stable and cooperative client behavior, while sudden deviations may suggest poisoning attempts, unreliable updates, or abnormal participation patterns. Similarly, accuracy trends should not be viewed independently; they must be analyzed alongside attack success rates, trust evolution, and communication overhead to understand the actual resilience of the framework.

This work is intended as both a research prototype and an analytical study of secure federated ecosystems. The experiments demonstrate how trust-aware aggregation combined with TEE-assisted validation can strengthen decentralized AI systems against adversarial influence while preserving collaborative learning.

The repository includes experimental outputs, evaluation metrics, and supporting scripts required to study the behavior of the framework under different training and attack scenarios.

Experiment DATASETS USED
On CUDA (3050 Chipset)
CIFAR100-8 CLients, 2 Corrupted    /Convergence time 8 - 10 Hours   /Available
AG News-16 Clients, 4 Corrupted    /Convergence time 4 - 5 Hours    /Available
MS COCO, 40 Clients, 8 Corrupted   /Convergence time 20 - 40 Hours  /Available Soon
