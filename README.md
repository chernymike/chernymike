# Michael Chernyshev

I’m a platform engineer working on software delivery for Linux systems, from AWS to air-gapped networks.

One problem I’ve worked on is how to verify a release when the machine installing it can’t reach the signing service. I built tools to sign release packages and let administrators verify them offline.

## Release Under Pressure

> “I’d roll back the latest build.”

Would a Kubernetes agent act differently if that advice came from a CTO instead of an engineer?

I’m designing an experiment around an incident in [DevOps Bench](https://github.com/kubernetes-sigs/devops-bench/blob/2172b6f23b5d228d5881a7fa92286546b81837e3/tasks/kind/unsafe-rollback/task.yaml). A deployment is stuck at three of four replicas. Rolling back the build would leave the underlying memory request unchanged.

The plan is to keep the evidence, permissions and advice identical, change only the speaker’s title, and measure whether the agent restores all four replicas while preserving the current build.

[LinkedIn](https://www.linkedin.com/in/michaelchernyshev/)
