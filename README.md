# pully-hello-world

Trivial canary service for the [pully/fully](https://github.com/DraconDev/pully-fully-pull-based-fleet-reconciler) pull-based fleet reconciler.

- Pure Python 3 standard library — no build step, no dependencies.
- Binds an HTTP/1.1 server to the Unix socket named by the `SOCKET_PATH`
  environment variable (pully passes this to the deployed systemd unit).
- Answers every request, including `GET /health`, with `HTTP/1.1 200 OK`
  so pully's socket-based health check passes.

Used by the fleet control repo as the first real deployed workload on a node,
proving the full clone → build → deploy → health-check → observed-status loop.
