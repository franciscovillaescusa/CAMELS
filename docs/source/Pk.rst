Power spectra
=============

The ``Pk`` folder contains the power spectra. The data is organized following the general hierarchical structure described in :ref:`suite_folders`.


For each simulation we povide the power spectrum of the total matter at all available redshifts. For the hydrodynamic simulations we have also provide power spectra for the gas, dark matter, stars, and black-holes components at all redshifts. The files containing the power spectra are named as:

``Pk_type_z=Z.ZZ.txt``

where ``type`` can be ``m`` (for total matter), ``g`` (for gas), ``c`` (for dark matter), ``s`` (for stars), or ``bh`` (for black-holes). ``Z.ZZ`` is the redshift of the snapshot.

The data, a simple txt file, can be read as follows

.. code::  python 

   import numpy as np

   # get the name of the file with the power spectrum
   f_Pk = 'CAMELS/Pk/SIMBA/LH_456/Pk_g_z=0.00.txt'

   # read the data
   k, Pk = np.loadtxt(f_Pk, unpack=True)

   # k  contains the wavenumbers in h/Mpc
   # Pk contains the power spectra measurements in (Mpc/h)^3

Sometimes it is useful to know the number of modes in each k-bin (e.g. if one wants to rebin the measured power spectrum). The file ``Number_of_modes.txt`` contains that information:

.. code:: python

   import numpy as np

   # get the name of the file containing the number of modes
   f_in = 'CAMELS/Pk/Number_of_modes.txt'

   # read the file
   k, Nmodes = np.loadtxt(f_in, unpack=True)

   # k      contains the wavenumbers in h/Mpc
   # Nmodes contains the number of modes in each k-bin

For snapshots at redshift zero, we additionally compute the power spectrum on all scales up to k = 1000 h/Mpc, with the small-computations performed using the `HIPSTER <https://github.com/oliverphilox/HIPSTER/>`_ code. This computes the Legendre multipoles of the power spectrum, P_ell(k), with a linear binning for k < 25 h/Mpc, and a logarithmic binning beyond. 

All-scale spectra are computed for each LH simulation from the IllustrisTNG, IllustrisTNG_DM and SIMBA suites in both real- and redshift-space and take the form ``Pk_type_allk_rsd_z=Z.ZZ.txt``, where ``rsd`` specifies the treatment of redshift-space distortions, either unspecified (real-space), or ``RSDX`` for distortions added along axis X. The file headers contain a variety of useful information about the sample and method hyperparameters.

As an example, the all-scale power spectrum of gas from simulation 42 in redshift-space is read in as follows:

.. code:: python

   import numpy as np

   # get the name of the file with the power spectrum
   f_Pk = 'CAMELS/Pk/IllustrisTNG/LH_42/Pk_g_allk_RS2_z=0.00.txt'

   # read the data
   k, Pk0, Pk2, Pk4 = np.loadtxt(f_Pk, unpack=True)

   # k  contains the wavenumbers in h/Mpc
   # Pk0 contains the power spectra monopole measurements in (Mpc/h)^3
   # Pk2 contains the power spectra quadrupole measurements in (Mpc/h)^3
   # Pk4 contains the power spectra hexadecapolef measurements in (Mpc/h)^3

All scale spectra can be computed for additional samples upon request.

CROCODILE
---------

Power spectra are also available for the CROCODILE suite (hydrodynamic, ``CROCODILE``) and its gravity-only counterpart (``CROCODILE_DM``), for the first-generation :math:`(25~h^{-1}{\rm Mpc})^3` boxes with :math:`256^3` particles (``L25n256``) and the second-generation :math:`(50~h^{-1}{\rm Mpc})^3` boxes with :math:`512^3` particles (``L50n512``):

``Pk/CROCODILE/L50n512/SB26/SB26_12/Pk_g_z=0.00.txt``

+------------------+----------+-----+-----+------+
| Suite            | Box      | CV  | 1P  | SB26 |
+==================+==========+=====+=====+======+
| ``CROCODILE``    | L25n256  | 27  | 101 | 128  |
+------------------+----------+-----+-----+------+
| ``CROCODILE``    | L50n512  | 27  | 101 | 256  |
+------------------+----------+-----+-----+------+
| ``CROCODILE_DM`` | L25n256  | 27  | 21  | 128  |
+------------------+----------+-----+-----+------+
| ``CROCODILE_DM`` | L50n512  | 27  | 21  | 256  |
+------------------+----------+-----+-----+------+

The 1P sets contain one fiducial run plus four one-at-a-time variations of each of the 26 parameters (a few variations are missing): in ``L25n256`` the fiducial run is ``1P_0``, in ``L50n512`` it is ``1P_p1_0``. Two of the second-generation SB26 runs, ``SB26_71`` and ``SB26_235``, end at :math:`z=2`, so their folders only contain spectra for :math:`z \geq 2`.

The first-generation CROCODILE CV runs are in folders ``CV_0`` … ``CV_26``. For the second-generation hydrodynamic runs the CV folders are named ``0`` … ``26``.

The files have the same format as for the other suites (two columns: :math:`k` in :math:`h\,{\rm Mpc}^{-1}` and :math:`P(k)` in :math:`(h^{-1}{\rm Mpc})^3`), and the same ``type`` labels: ``m``, ``g``, ``c``, ``s`` and ``bh`` for the hydrodynamic runs, and ``m`` only for ``CROCODILE_DM``. The available redshifts are:

- ``CROCODILE/L25n256``: all 91 snapshots, from :math:`z=14.91` to :math:`z=0`.
- ``CROCODILE/L50n512``: 10 redshifts, :math:`z = 0, 0.5, 1, 2, 3, 5, 6.89, 9, 11.92, 14.91`.
- ``CROCODILE_DM/L50n512``: 25 redshifts between :math:`z=14.91` and :math:`z=0`.

For the second-generation hydrodynamic runs we also provide cross-power spectra between stars and total matter, and between black holes and total matter, at :math:`z = 0, 0.5, 1, 2, 3, 5`. They are named ``XPk_s_m_z=Z.ZZ.txt`` and ``XPk_bh_m_z=Z.ZZ.txt`` and have the same two-column format:

.. code:: python

   import numpy as np

   f_XPk = 'CAMELS/Pk/CROCODILE/L50n512/CV/0/XPk_s_m_z=0.00.txt'
   k, XPk = np.loadtxt(f_XPk, unpack=True)   # stars x total matter, (Mpc/h)^3

The parameter values of each simulation are listed in the CROCODILE row of the parameters page (:doc:`parameters`).
