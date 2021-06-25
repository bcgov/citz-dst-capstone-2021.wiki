Run-book 1
------------------

Openshift Build Failed

`
> app@0.1.0 build /opt/app-root/src/client``
> react-scripts build``
Creating an optimized production build...``
The build failed because the process exited too early. This probably means the system ran out of memory or someone called `kill -9` on the process.
`

Cause:

  > Not enough memory: see [npm-run-build-exits-too-early](https://create-react-app.dev/docs/troubleshooting/#npm-run-build-exits-too-early)

Solution:

  > Increase the request for memory higher than 2Gi