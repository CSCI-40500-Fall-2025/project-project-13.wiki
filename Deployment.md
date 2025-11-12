[Link to Deployments](https://github.com/CSCI-40500-Fall-2025/project-project-13/deployments/snapshot)

[Link](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/f28e20ca659d415296f2064edb66a81b41c384e2/.github/workflows/snapshot-release.yml#L4-L11) 
- The deployment and snapshot only commence if the tests (CI) Github Action successfully completes. 
- Deployment and snapshots depend on the tests (CI) Github Action, therefore they run on every commit to the main branch since the tests do.

[Example Deployment](https://github.com/CSCI-40500-Fall-2025/project-project-13/releases/tag/snapshot-15) 

