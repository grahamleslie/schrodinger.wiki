Create a **Pipeline** to monitor a set of branches on a repository. If a new commit exists for a monitored branch, the repository will be cloned, and the image defined by the `Dockerfile.schrodinger` will be built and run.

* **Name**: the name of the **Pipeline**.
* **Repo**: the SSH repository URL.  Schrodinger will clone the repository using this URL using the SSL certificates passed to it.
* **Triggers**: which branches should be monitored for changes.
* **Domain**: any **Secrets** with the same **Domain** (or `global`) will be automatically injected as build arguments when the **Pipeline** image is built, and environment variables when the **Pipeline** image is run.