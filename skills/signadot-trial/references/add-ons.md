# Combining add-ons

Read this when the first request names an add-on or a mesh, or once the user picks one (SKILL.md, "The menu").

- **Service mesh:** named in the first request: install it during setup (its file's "Install before HotROD"), and
  the basics run on it. Picked after the basics: each mesh gets its own namespace with its own copy of HotROD, next
  to the basics (`references/infra/add-mesh.md`); nothing running is removed. Istio
  and Istio ambient share one Istio install and run side by side. The operator can't work with Linkerd and Istio at
  once, so run the Istio picks first and ask before switching to Linkerd (add-mesh.md has the question).
- **Namespaces:** HotROD runs in `hotrod`, and a mesh's copy in `hotrod-istio`, `hotrod-ambient` or
  `hotrod-linkerd`. Every other demo app runs in its own namespace, named in its file. Never
  deploy two apps into one namespace, and never change a namespace the trial didn't create. If a namespace
  already exists on an existing cluster, ask before using it, and don't record it for teardown
  (`references/setup/cluster.md` §1).
- **Memory:** add up the basics and each pick from the scenario index in SKILL.md, compare with `docker_mem_gb`, and settle it before
  starting. A mesh copy whose scenario is done can be removed to make room (add-mesh.md, "Tear down"); its page
  stays.
- **Demo apps** other than HotROD come from `signadot/examples`, fetched once at a pinned commit
  (`references/setup/cluster.md` §2). Start their deploys as soon as they're picked, so image pulls overlap the
  scenarios before them.
- **Order:** the basics (isolated-change, multi-service-preview, local-development), always first and in that order;
  then the meshes (Istio, Istio
  ambient, then Linkerd); then data, async (Kafka first, then the menu order) and testing (jobs, then plans). Kafka,
  jobs and plans reuse the driver sandbox from the two-service scenario, and create it if the user skipped that
  scenario.
