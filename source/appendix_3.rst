
.. _appendix-3--firewall-configuration:

Appendix 3: Firewall Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

NI Linux RT in the SNAC configuration uses firewalld
(https://firewalld.org/) to filter network traffic. This appendix
reproduces the NI Linux RT firewalld guide from the nilrt-docs site
(https://nilrt-docs.ni.com/firewalld/firewalld.html) verbatim, followed
by :ref:`snac-firewall-changes`, which describes how the SNAC
configuration changes the NI Linux RT firewall. Where the two differ, the
SNAC section applies to SNAC systems.

.. warning::

    Under SNAC, the default zone (``public``) is the plain network, not
    the WireGuard tunnel. The examples in the NI Linux RT guide open
    services in the default zone, which exposes those services outside
    the tunnel. To open a service only through the tunnel, refer to
    :ref:`snac-firewall-opening-additional-services`.

.. include:: ./nilrt-docs/firewalld.rst


.. _snac-firewall-changes:

==================================
SNAC Changes to the NILRT Firewall
==================================

.. _snac-firewall-enabling-and-resetting:

Enabling and Resetting the Firewall
===================================

The NI Linux RT firewall is disabled by default. ``nilrt-snac configure``
installs firewalld, enables it by setting ``firewall.enabled`` to
``True`` in the ``SystemSettings`` section of
``/etc/natinst/share/ni-rt.ini``, and starts it. Do not disable the
firewall on a SNAC system; ``nilrt-snac verify`` fails if
``firewall.enabled`` is not ``True`` or if firewalld is not running.

``nilrt-snac configure`` also runs
``firewall-offline-cmd --reset-to-defaults`` before it applies the SNAC
rules. This erases all user customizations to the firewall, so you must
re-apply them yourself after each run. Services declared by NI software
are restored automatically (refer to
:ref:`snac-firewall-declared-services`).


.. _snac-firewall-zones-and-policies:

SNAC Zones and Policies
=======================

In addition to zones, firewalld organizes rules into *policies*. Each
policy has one or more ingress and egress zones. The pseudo-zone
``HOST`` represents the local host itself; the pseudo-zone ``ANY`` is the
complement of ``HOST``. A policy matches packets that flow from one of
its ingress zones to one of its egress zones, and defines what is done
with them. For more information, refer to the firewalld documents
"Concepts" (https://firewalld.org/documentation/concepts.html) and
"Architecture" (https://firewalld.org/documentation/architecture.html).

SNAC adds the WireGuard interface ``wglv0`` to the ``work`` zone. All
other network interfaces remain in the default zone, ``public``.

SNAC defines firewall rules separately for outbound and inbound
traffic. This requires explicitly constructed policies to manage
outbound traffic rules; for symmetry, inbound policies are also created.
(This is contrary to the typical firewalld practice of adding services
to zones rather than policies; when added to a zone, the rule is always
interpreted as inbound.) The SNAC configuration uses the following
policies:

+------------------+---------------+--------------+
| Policy name      | Ingress       | Egress       |
+==================+===============+==============+
| ``work-in``      | ``work``      | ``HOST``     |
+------------------+---------------+--------------+
| ``work-out``     | ``HOST``      | ``work``     |
+------------------+---------------+--------------+
| ``public-in``    | ``public``    | ``HOST``     |
+------------------+---------------+--------------+
| ``public-out``   | ``HOST``      | ``public``   |
+------------------+---------------+--------------+
| ``ni-dropins``   | ``public``,   | ``HOST``     |
|                  | ``work``      |              |
+------------------+---------------+--------------+

SNAC creates the ``work-in``, ``work-out``, ``public-in``, and
``public-out`` policies. The ``ni-dropins`` policy is provided by NI
Linux RT (the ``ni-firewall-dropins`` package), not by SNAC.

Allowed traffic through the public zone, as controlled by the ``public-in``
and ``public-out`` policies, generally includes everything necessary for the
RT target to configure itself on the local network and to let it be
managed through secured facilities. For inbound traffic, this includes
ssh, ICMP, and WireGuard. For outbound traffic, this includes DHCP,
ICMP, HTTPS (for opkg), WireGuard, DNS, and NTP.

SNAC blocks unencrypted HTTP (port 80) in both directions by default.
Inbound HTTP to the device is rejected on both zones, unless installed
NI software declares the ``http`` service (see
:ref:`snac-firewall-declared-services`). Neither the ``public-out``
nor the ``work-out`` policy allows outbound HTTP. opkg must therefore
reach package feeds on other hosts over HTTPS. A feed configured with
an ``http://`` URL that points at another host fails under SNAC.

Traffic that stays on the device is not filtered. For example, NI
Hardware Manager serves offline feeds through an SSH reverse tunnel: it
points the device's feeds at ``http://127.0.0.1:<port>``, and sshd on the
device forwards those requests to the Windows host over the SSH
connection. The only network traffic is inbound ssh, which SNAC allows,
so these feeds keep working under SNAC.

Allowed traffic through the work zone, as controlled by the ``work-in`` and
``work-out`` policies, generally includes protocols necessary for NI
software operations. This includes (but is not limited to) LabVIEW RT,
LabVIEW VI Server, NI Service Locator, and several other internal
services.

Unmatched traffic is generally rejected, not dropped. The distinction is
that ``REJECT`` will emit an ICMP error message, but ``DROP`` will emit nothing.
This is an expedient for efficient system development, and while
generally following best practices, high-security deployments should
consider changing the targets for ``public-in`` and ``public-out`` to ``DROP``.

For more information about the exact nature of the firewall
configuration installed by nilrt-snac, consult the source code,
installed at ``/usr/lib/nilrt-snac/nilrt_snac/_configs/_firewall_config.py``
(also viewable at GitHub `here <https://github.com/ni/nilrt-snac/blob/master/nilrt_snac/_configs/_firewall_config.py>`__).


.. _snac-firewall-declared-services:

Services Declared by NI Software
================================

The NI Linux RT guide above describes how packages declare the services
they need with marker files in ``/etc/ni/firewall/open.d/``, and how
``ni-firewall-apply`` opens them in the ``ni-dropins`` policy. Because
that policy applies to traffic from both the ``public`` and ``work``
zones, a declared service on a SNAC system is reachable on the network
directly, not only through the WireGuard tunnel. NI software declares a
service this way only when that service is suitable for use outside the
tunnel. NI services that are not declared remain reachable only through
the tunnel, as allowed by the ``work-in`` policy. As more NI software
declares its services, more NI services become reachable without the
tunnel.

The resulting inbound behavior on a SNAC system is:

+-----------------------------------+-------------------+-------------------+
| Inbound service                   | Public zone       | Work zone         |
|                                   |                   | (WireGuard)       |
+===================================+===================+===================+
| Declared by a marker file         | Allowed           | Allowed           |
+-----------------------------------+-------------------+-------------------+
| NI service allowed by ``work-in`` | Rejected          | Allowed           |
| and not declared by a marker file |                   |                   |
+-----------------------------------+-------------------+-------------------+
| ``ssh`` and ICMP                  | Allowed           | Allowed           |
+-----------------------------------+-------------------+-------------------+
| ``wireguard``                     | Allowed           | Not applicable    |
+-----------------------------------+-------------------+-------------------+
| Anything else, including ``http`` | Rejected          | Rejected          |
| and ``https``                     |                   |                   |
+-----------------------------------+-------------------+-------------------+

Do not add services to, or remove services from, the ``ni-dropins``
policy by hand. ``ni-firewall-apply`` manages its contents, and
``nilrt-snac configure`` empties it and then runs ``ni-firewall-apply``
to restore the declared services.


.. _snac-firewall-core-services:

Core NI Services
================

On a system without SNAC, installing ``ni-firewalld-servicedefs`` opens
the core NI services (``ni-service-locator``, ``ni-mxs``,
``ni-logos-xt``, ``http``, ``https``, and ``mdns``) in the ``public``
zone. SNAC removes them from the ``public`` zone. The ``work-in`` policy
allows ``ni-service-locator``, ``ni-mxs``, ``ni-logos-xt``, and ``mdns``
through the WireGuard tunnel only; ``http`` and ``https`` remain closed
on both zones.

Installing or upgrading ``ni-firewalld-servicedefs`` opens the core
services in the ``public`` zone again, which exposes them outside the
tunnel. ``nilrt-snac verify`` reports this as an error. Run
``nilrt-snac configure`` again to remove them.

If installed NI software declares a core service with a marker file, the
service is opened in the ``ni-dropins`` policy, and is reachable on both
zones like any other declared service.


.. _snac-firewall-opening-additional-services:

Opening Additional Services Under SNAC
======================================

The SNAC configuration only enables a minimal set of NI services across
the firewall --- primarily what is needed for LabVIEW RT and DAQmx ---
in addition to the services declared by installed NI software. It is
anticipated that many users may require additional firewall rules for
their own applications.

To open a service only through the WireGuard tunnel, add it to the
``work-in`` policy instead of to the default zone. For instance, the
command to open incoming traffic to UDP port 2222 in the running
configuration is:

.. code-block:: bash

    firewall-cmd --policy=work-in --add-port=2222/udp

When possible, use the NI service definitions described in the NI Linux
RT guide above instead of numeric ports. This may improve the
readability of firewall rules and future-proof those rules against
future changes. For instance, ``2222/udp`` is ostensibly used by
Ethernet/IP Explicit Messaging; the following will enable all ports used
by that protocol, both ``2222/udp`` and ``44818/tcp``:

.. code-block:: bash

    firewall-cmd --policy=work-in \
        --add-service=ethernet-ip-explicit

That command updates the running firewalld configuration, but not the
permanent configuration. To persist the change, add ``--permanent``:

.. code-block:: bash

    firewall-cmd --permanent --policy=work-in \
        --add-service=ethernet-ip-explicit

A service declared by a marker file, as described in the NI Linux RT
guide above, is opened on both the ``public`` and ``work`` zones.
Declare a service this way only if it is suitable for use outside the
WireGuard tunnel.

At present, some NI services remain generally incompatible with
firewalls, typically because their listening ports are dynamically
allocated. If one of these services are needed, the firewall (across the
work zone, i.e. the WireGuard interface) may need to be disabled. This
can be accomplished with

.. code-block:: bash

    firewall-cmd --policy=work-in --set-target=ACCEPT
    firewall-cmd --policy=work-out --set-target=ACCEPT


.. _snac-firewall-network-interfaces:

Network Interfaces Under SNAC
=============================

The following command adds interface eth1 to the work zone, making it as
trusted as ``wglv0``.

.. code-block:: bash

    firewall-cmd --zone=work --add-interface=eth1

That command updates the running firewalld configuration, but not the
permanent configuration. To persist the change, add ``--permanent``:

.. code-block:: bash

    firewall-cmd --permanent --zone=work --add-interface=eth1

Users with dedicated private networks for e.g. plant operations are
expected to define their own zones and policies as appropriate for their
own applications. For instance, EtherCAT traffic over eth1 should happen
in a separate zone from work or public.

The ``ni-dropins`` policy applies only to the ``public`` and ``work``
zones. An interface that you move to any other zone, such as ``drop``,
``block``, or a zone of your own, does not receive the services declared
by NI software.


.. _snac-firewall-verification:

Verifying the SNAC Firewall
===========================

``nilrt-snac verify`` checks the firewall configuration. In addition to
the SNAC zones and policies, it can report the following errors:

* An always-on NI service (``ni-service-locator``, ``ni-mxs``,
  ``ni-logos-xt``, ``http``, ``https``, or ``mdns``) is enabled in the
  public zone. Run ``nilrt-snac configure`` again to remove it (refer to
  :ref:`snac-firewall-core-services`).
* A service declared by a marker file is missing from the ``ni-dropins``
  policy. This usually means that ``ni-firewall-apply`` failed, for
  example because a marker file names a service that firewalld does not
  define. Run ``ni-firewall-apply`` to see the error, and correct or
  remove the marker file. Then run ``ni-firewall-apply`` again to apply
  the change, and run ``nilrt-snac verify`` again.
* The ``ni-dropins`` policy is missing or has been modified. Make sure
  the ``ni-firewall-dropins`` package is installed, and run
  ``nilrt-snac configure`` again.

These checks cover both the permanent firewalld configuration and, while
firewalld is running, the runtime configuration. Each error names the
configuration it applies to.


.. _snac-firewall-limitations:

SNAC Firewall Limitations
=========================

NI Linux RT does not support filtering by DNS hostnames; hosts can only
be filtered by IP address.

.. _mdns-limitation:

Under SNAC, hosts cannot find the target with mDNS (multicast DNS). NI
Linux RT still runs the Avahi mDNS daemon, and NI services still
register their mDNS records, but no host receives them:

* The ``public-in`` and ``public-out`` policies do not allow the
  ``mdns`` service (``5353/udp``), so mDNS queries from the local
  network get no answer.
* The WireGuard interface ``wglv0`` is a point-to-point interface that
  does not support multicast, so Avahi does not use it.

As a result, ``<hostname>.local`` names do not resolve, and NI
discovery does not find the target. This affects NI Hardware Manager
and adding a target to a LabVIEW project by discovery. Add the
target by its IPv4 address instead, or by a hostname that your site's
DNS resolves. Through the WireGuard tunnel, use the target's WireGuard
address (see
:ref:`appendix-2--connect-the-labview-host-and-nilrt-system-using-wireguard`).

To know the target's IPv4 address on the local network, do one or more
of the following:

* Record the address before you run ``nilrt-snac configure``, for
  example from the output of ``ip addr``.
* Give the target a static IP address, or a DHCP reservation on your
  DHCP server, so that the address does not change.
* Look up the target's current address in your DHCP server's lease
  table.

Support for mDNS-based discovery under SNAC is being considered for a
future release.
