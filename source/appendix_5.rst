
.. _appendix-5:

Appendix 5: Additional Security and System Tools for NILRT
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This appendix provides installation and configuration instructions for additional security and system tools available for NILRT systems.

.. include:: ./nilrt-docs/usbguard.rst

.. include:: ./nilrt-docs/clamav.rst

.. _appendix-5-aide:

.. include:: ./nilrt-docs/aide.rst


.. _snac-aide:

===============
AIDE Under SNAC
===============

The NILRT AIDE guide above applies to SNAC systems.
AIDE reports files that are added, removed, or changed in the monitored parts of the filesystem, which can reveal an intrusion.
The system owner is responsible for reviewing AIDE's results in the system log and for investigating unexpected differences.

.. _snac-aide-configuration:

Configuring AIDE
================

``nilrt-snac configure`` installs the ``aide`` package if it is not installed.
It does not change the AIDE policy in ``/etc/aide.conf`` or the check schedule.

``nilrt-snac configure`` changes system files outside of ``opkg``.
When it finishes, it runs ``/etc/init.d/aide-init reinit`` to rebuild the baseline in the background, so that later checks do not report the changes that SNAC made.
The baseline rebuilds that run during ``nilrt-snac configure`` may log ``rebaseline: ... not accounted for by opkg packages`` warnings that list these files, such as the firewalld policies in ``/etc/firewalld/policies/``.
These warnings are expected.

.. _snac-aide-verification:

Verifying AIDE
==============

``nilrt-snac verify`` fails unless all of the following are true:

* The ``aide`` package is installed.
* ``/etc/aide.conf`` exists and is not empty.
* ``/usr/sbin/aide-check`` is executable.
* ``/etc/cron.d/aide-check`` has an entry that runs ``/usr/sbin/aide-check`` as ``root``, such as the default ``0 0 * * * root /usr/sbin/aide-check``.
  You can change the schedule, but keep ``root /usr/sbin/aide-check`` at the end of the entry, and do not use ``@reboot``.
  ``nilrt-snac verify`` does not check that the schedule is valid.
* The ``disableCron`` token in the ``RTLog`` section of ``/etc/natinst/share/ni-rt.ini`` is not ``true``.
* ``crond`` is running.
* ``aide-init`` starts at boot.
* The baseline database ``/var/lib/aide/aide.db.gz`` and its checksum ``/var/lib/aide/aide.db.gz.sha256`` exist and match.
  On the first boot after imaging, ``aide-init`` builds the baseline in the background, and ``nilrt-snac verify`` fails until it finishes.
  If the baseline does not match its checksum, ``aide-check`` does not run; investigate as described in the troubleshooting section above, then run ``/etc/init.d/aide-init reinit``.

``nilrt-snac verify`` does not run an integrity check and does not report AIDE's results.
To skip these checks, disable the ``aide`` module in ``/etc/snac/snac.conf`` (refer to :ref:`snac-configuration-file`).
