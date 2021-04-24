Helm provides a hook mechanism to allow chart developers to intervene at certain points in a release's life cycle. For example, you can use hooks to:

* Load a ConfigMap or Secret during install before any other charts are loaded.
* Execute a Job to back up a database before installing a new chart, and then execute a second job after the upgrade in order to restore data.
* Run a Job before deleting a release to gracefully take a service out of rotation before removing it.


Hooks work like regular templates, but they have special annotations that cause Helm to utilize them differently. In this section, we cover the basic usage pattern for hooks