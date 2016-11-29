Things to test before a release, not currently covered by our integration tests:

- [ ] Start a 2 node cluster and leave a UI connected, watch for performance regression
- [ ] Run a Scope cluster on ECS
- [ ] Run Scope on https://github.com/microservices-demo/microservices-demo/
- [ ] Run Scope on Docker For Mac
- [ ] Start and stop Scope in standalone mode
  - [ ] Linux
  - [ ] docker-machine
- [ ] Connect probes from release candidate to Weave Cloud
  - [ ] Local scope in probe-only mode connects to Weave Cloud and renders correctly
    - [ ] dev
    - [ ] prod
  - [ ] Controls appear for containers and function correctly
    - [ ] dev
    - [ ] prod
  - [ ] No new errors in logging or telemetry
    - [ ] dev
    - [ ] prod

## Things to think about
- ECS Integration
- Kubernetes Integration
- CPU and memory usage