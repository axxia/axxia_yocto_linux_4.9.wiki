# Development Guide

A basic understanding of Git is required.  The notes referenced in the
LSI wikis, [[Git Notes|Git]], are only quick notes, not an overview of
Git.

If you see anything that needs to be updated, send email to
john.jacques@lsi.com.

## U-Boot Branches and Targets

### lsi-v2010.03

This is the branch for PowerPC support (3400 and 3500).  All changes
should build and boot Linux on all the targets described in the wiki
(https://github.com/lsigithub/lsi_axxia_uboot/wiki/Readme_lsi-v2010.03).

### lsi-v2013.01.01

This is the branch for ARM support (5500).  All changes should build
and boot Linux on all the targets described in the wiki
(https://github.com/lsigithub/lsi_axxia_uboot/wiki/Readme_lsi-v2013.01.01).

## Linux 3.4 Branches and Targets

### standard/lsi/base

This is the branch for all Axxia support, PowerPC and ARM.  All
changes should build and boot on all supported targets.

### standard/preempt-rt/lsi/base

Do not check anything in on this branch.  You need to verify that the
changes on standard/lsi/base merge cleanly and that once merged, the
preempt-rt branch builds and boots on all supported targets.  The
default configurations for preempt-rt
(arch/powerpc/configs/lsi\_rt\_defconfig and
arch/arm/configs/lsi\_rt\_defconfig) is part of the standard/lsi/base
branch.  If the default configurations need to be changed, check the
changes into the standard/lsi/base branch, not
standard/lsi/preempt-rt/base.

## Linux 3.10 Branches and Targets

### standard/lsi/base

This is the branch for all Axxia support, PowerPC and ARM.  All
changes should build and boot on all supported targets.

### standard/preempt-rt/lsi/base

Do not check anything in on this branch.  You need to verify that the
changes on standard/lsi/base merge cleanly and that once merged, the
preempt-rt branch builds and boots on all supported targets.  The
default configurations for preempt-rt
(arch/powerpc/configs/lsi\_rt\_defconfig and
arch/arm/configs/lsi\_rt\_defconfig) is part of the standard/lsi/base
branch.  If the default configurations need to be changed, check the
changes into the standard/lsi/base branch, not
standard/lsi/preempt-rt/base.

## Making Changes

1. Make all changes on a separate branch, never on one of the main branches.
2. Keep the separate branch up to date.  There should be no conflicts
   or automatic merges required to merge the changes back to the main
   branch.  'git rebase' is useful here.
3. For all commits in the U-Boot, Linux, or Yocto trees, add the
   "--signoff" option and following the guidlines at
   http://www.openembedded.org/wiki/Commit_Patch_Message_Guidelines.
4. Follow the Linux coding style,
   https://www.kernel.org/doc/Documentation/CodingStyle or in your
   Linux source tree, Documentation/CodingStyle, for Linux and U-Boot.
5. Run scripts/checkpatch.pl (Linux) or tools/checkpatch.pl (U-Boot)
   before pushing.  Note that checkpatch.pl requires a fairly recent
   version of perl, so you may have to use one of the newer hosts.
   * First make sure the files that you're about to change are clean.
     Since we weren't doing this initially, some cleanup may be
     required.  Use "checkpatch.pl --file <file>" and clean up any
     errors or warnings.  Check in these changes as a separate commit.
   * Make the changes needed and commit in logical units.
6. Make sure that, for all supported targets, the changes build and boot.
7. Push the branch to the repository and inform the gatekeeper when done.

## Gatekeeper

For a particular repository, at a particular time, someone will be the
gatekeeper.  Merging changes into one of the main branches should
always be done by the gatekeeper.

## An Example

1. Make the changes on a branch based on the branch the changes should
   eventually be merged into.
2. Run scripts/checkpatch.pl (Linux) or tools/checkpatch.pl (U-Boot).
   There should be no errors and few, if any, warnings.
3. Check that modified branch builds and boots on all supported
   targets.
4. Push the modified branch to the repository, and send the gatekeeper
   a merge request.
5. Once the changes have been merged, delete the modified branch both
   locally and remotely.

## Document Version

```text
$Revision: 1.2 $
$Date: 2014/04/18 14:39:15 $
```
