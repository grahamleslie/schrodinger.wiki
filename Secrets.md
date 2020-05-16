Create a **Secret** to inject a configuration value or secret value when the Pipeline builds or runs the image.

* **Name**: the name of the **Secret**.
* **Value**: the value of the **Secret**.
* **Domain**: when a **Pipeline** is run, any **Secrets** with a matching value for **Domain** will be injected as build arguments to the image build and environment variables to the image run.  Any **Secrets** with the **Domain** value `global` will be injected into every **Pipeline** run, regardless of the **Pipeline's** **Domain**.
