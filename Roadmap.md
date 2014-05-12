This library's primary focus is on a few key areas core to writing, running, monitoring, and debugging clusters in Python. These are:

* local execution using Storm ``LocalCluster`` (DONE)
* Python dependency management, utilizing virtualenv tooling (DONE)
* an enhanced Pythonic support library (DONE)
* remote debugging that exposes ``pdb`` on each spout/bolt over a socket (IN PROGRESS)
* logging and log tailing using the ``logging`` module and ``fabric`` (NOT STARTED)
* post-mortem debugging support that saves stack trace objects for ``pdb.pm()`` (NOT STARTED)
* out-of-box Sentry/Raven support (NOT STARTED)
* decorator versions for Bolts and Spouts, ``@bolt`` and ``@spout`` (NOT STARTED)
* generator / co-routine based Bolts and Spouts (NOT STARTED)