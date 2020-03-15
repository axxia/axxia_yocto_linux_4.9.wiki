# Overview

This repository contains the port of Yocto Linux to Axxia.

## Branches

Some branches are duplicates of the branches with the same name from
the Yocto Linux branch at git://git.yoctoproject.org/linux-yocto-4.9.
Those branches are

* master
* standard/base
* standard/preemp-rt/base
* standard/axxia/base
* standard/preempt-rt/axxia/base

The following local development branches contain commits that have not
yet been accepted by the Yocto project.

* standard/axxia-dev/base
* standard/preempt-rt/axxia-dev/base

Occasionally, some of the branches get renamed or recreated to clean
up the commit history.  This makes it impossible to update clones.
When this happens, existing clones can no longer be used.  An attempt
is made to communicate this, but because there is no connection
between clones and the repository, it is not possible to be sure
everyone gets notified.  If 'git pull' fails, try a fresh clone.

The original branch is saved in case commit history etc. is needed.
Here are the changes and the names of the saved branches.

For releases through axxia_1.3/axxia_rt_1.3

    standard/axxia-dev/base_axxia_1.3
    standard/axxia-dev/preempt-rt_axxia_rt_1.3

For release axxia_1.4/axxia_rt_1.4

    standard/axxia-dev/base_axxia_1.4
    standard/axxia-dev/preempt-rt_axxia_rt_1.4

For release axxia_1.5/axxia_rt_1.5
use

    standard/axxia-dev/base_axxia_1.5
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.5

For release axxia_1.6/axxia_rt_1.6
use

    standard/axxia-dev/base_axxia_1.6
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.6

For releases after axxia_1.6/axxia_rt_1.6 through axxia_1.9/axxia_rt_1.9,
use

    standard/axxia-dev/base_axxia_1.9
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.9

For releases after axxia_1.9/axxia_rt_1.9 through axxia_1.12/axxia_rt_1.12,
use

    standard/axxia-dev/base_axxia_1.12
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.12

For releases after axxia_1.12/axxia_rt_1.12 through axxia_1.15/axxia_rt_1.15,
use

    standard/axxia-dev/base_axxia_1.15
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.15

For axxia_1.16/axxia_rt_1.16
use

    standard/axxia-dev/base_axxia_1.16
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.16

For axxia_1.17/axxia_rt_1.17
use

    standard/axxia-dev/base_axxia_1.17
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.17

For axxia_1.18/axxia_rt_1.18
use

    standard/axxia-dev/base_axxia_1.18
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.18

For releases axxia_1.19/axxia_rt_1.19 through axxia_1.23/axxia_rt_1.23
use

    standard/axxia-dev/base_axxia_1.23
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.23

Releases 1.24 and 1.25 are no longer avaiable (lost in a rebase).

For axxia_1.26/axxia_rt_1.26
use

    standard/axxia-dev/base_axxia_1.26
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.26

After that, use

      standard/axxia-dev/base
      standard/preempt-rt/axxia-dev/base

## Versions

The first number in the Axxia version number is the branch.  At
present, there is only one branch, 1.
