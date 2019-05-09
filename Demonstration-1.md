## Purpose

Demonstration 1 contains a simple example of an ETCE Test
Directory. We'll use it to show the workflow of executing a test and
to introduce these main ideas:

* An ETCE Test defines the way a sequence of applications is executed
on a set of hosts. In an EMANE context, an ETCE Test corresponds to an
EMANE emulation.
* An ETCE Test is defined in an ETCE Test Directory - a directory of
application configurations organized by host that includes test.xml
and steps.xml ETCE files.
* The `etce-test` application operates on ETCE Test Directories - to
list and execute the underlying Tests.
* As with most ETCE operations, executing a Test results in
configurations and outputs written in a structured way to the ETCE
Work Directory.

To learn to use ETCE really means to learn how to create ETCE Test
Directories, how to run etce-test and how to navigate ETCE Work
Directory contents for troubleshooting and analyzing test outputs.

## Activity 1 - Listing Test Contents

```
[me@host]$ etce-test list python-etce-tutorial
01.hello_etce
02.hello_lxc
03.emane
04.templates

[me@host]$ etce-test list -v python-etce-tutorial 01.hello_etce
-------------
01.hello_etce
-------------
location:
  python-etce-tutorial/01.hello_etce
  description:

    Demonstrate a minimal test with
        a single field node (localhost)
            and a single step (say.hello).

overlays:
```
