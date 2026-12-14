.. _adsp otp:

OTP programming
===============

The ADSP processors have a one-time programmable (OTP) memory that holds
the secure boot keys, boot settings, an anti-rollback counter and general
purpose data. U-Boot programs it with the ``fuse writebuff`` command, from a
buffer that ``tools/adsp_otp_buf.py`` builds on the host from a JSON
description. U-Boot checks the whole buffer against the part before it
programs anything.

.. warning::

   OTP programming cannot be undone. Always run a buffer as a dry run first.

The following pages describe each processor family.

.. toctree::
   :glob:

   *-otp
