## Purpose

Demonstration 3 breaks from the first two mock demos. ETCE was
written to test EMANE. It's reason for being is to make writing
and running EMANE emulations easier. The list of project Wrappers
in the last demonstration makes clear that network emulation is
ETCE's domain.

Demonstration 3 gets going along this path. In this demonstration
we'll run [emane-tutorial demonstration
3](https://github.com/adjacentlink/emane-tutorial/wiki/Demonstration-3)
using ETCE. Most of the necessary background for this demonstration is
already covered. The main goal here is to orient users to what
an EMANE emulation looks like in ETCE. Still, we'll cover some new things:

1. Our demonstration **ETCE Plan File** adds a new section, `containertemplates`,
   that reduces duplication in building containers by allowing incremental
   definition through inheritence.

2. We'll introduce an execution graph to help visualize the connection
   between test steps, hosts and input files for understanding
   how an ETCE test executes.


## Activity 1 - LXC Plan Revisited

The Demonstration 3 LXC Plan File is `03.emane/doc/lxcplan.xml`:

```
<?xml version="1.0" encoding="UTF-8"?>
<lxcplan>
  <containertemplates>
    <containertemplate name="node">
      <parameters>
        <parameter name="lxc.tty" value="1"/>
        <parameter name="lxc.pts" value="128"/>
        <parameter name="lxc.console" value="none"/>
        <parameter name="lxc.mount.auto" value="proc sys cgroup"/>
      </parameters>
      <interfaces>
        <interface bridge="br.ctl" hosts_entry_ipv4="${lxc_name}">
          <parameter name="lxc.network.type" value="veth"/>
          <parameter name="lxc.network.name" value="backchan0"/>
          <parameter name="lxc.network.flags" value="up"/>
          <parameter name="lxc.network.hwaddr" value="02:00:${'%02x' % lxc_index}:01:00:${'%02x' % lxc_index}"/>
          <parameter name="lxc.network.ipv4" value="10.76.0.${lxc_index}/16"/>
          <parameter name="lxc.network.veth.pair" value="veth.ctl.${lxc_index}"/>
        </interface>
        <interface bridge="br.ota">
          <parameter name="lxc.network.type" value="veth"/>
          <parameter name="lxc.network.name" value="ota0"/>
          <parameter name="lxc.network.flags" value="up"/>
          <parameter name="lxc.network.hwaddr" value="02:00:${'%02x' % lxc_index}:02:00:${'%02x' % lxc_index}"/>
          <parameter name="lxc.network.ipv4" value="10.77.0.${lxc_index}/16"/>
          <parameter name="lxc.network.veth.pair" value="veth.ota.${lxc_index}"/>
        </interface>
      </interfaces>
      <initscript>#!/bin/bash

# make node for tun device
mkdir /dev/net
mknod /dev/net/tun c 10 200

pidfile="${lxc_directory}/var/run/sshd.pid"
/usr/sbin/sshd -o "PidFile=$pidfile" -o "PermitRootLogin=yes" -o "PasswordAuthentication=no"
      </initscript>
    </containertemplate>
  </containertemplates>
  <hosts>
    <host hostname="localhost">
      <bridges>
        <bridge name="br.ctl">
          <ipaddress>
            <ipv4>10.76.0.200/16</ipv4>
          </ipaddress>
        </bridge>
        <bridge name="br.ota">
          <ipaddress>
            <ipv4>10.77.0.200/16</ipv4>
          </ipaddress>
        </bridge>
      </bridges>
      <containers>
        <container lxc_name="helper" lxc_indices="201" template="node"/>
        <container lxc_name="node-${'%03d' % lxc_index}" lxc_indices="1-10" template="node"/>
      </containers>
    </host>
  </hosts>
</lxcplan>
```

It describes the network `etce-lxc` builds for Demonstration 3:

![demo3-network](https://github.com/adjacentlink/python-etce-tutorial/wiki/img/demo3-network.png)


## Activity 2 - Execution Graph

## Activity 3 - Run The Demo


