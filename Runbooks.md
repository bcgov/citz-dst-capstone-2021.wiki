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

  > Could be due to node evacuation on the cluster

Solution:

  > Restart the jobs on github actions