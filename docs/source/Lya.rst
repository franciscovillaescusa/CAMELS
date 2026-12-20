Lyman-alpha spectra
===================

The ``Lya`` folder contains the mock Lyman-:math:`\alpha` spectra. The data is organized following the general hierarchical structure described in :ref:`suite_folders`.


For each simulation snapshot we provide Lyman-alpha spectra for 5,000 random sightlines. These spectral lines are contained within an hdf5 file and can be read using the same code they were generated with.

The data is organized such that the spectra corresponding to a snapshot resides in an appropriately named folder within the simulation folder. The spectra files are located at

``suite/sim/SPECTRA_0##/Lya-spectra.hdf5``

where ``suite`` can be ``IllustrisTNG``, ``SIMBA`` or ``CROCODILE`` (see :ref:`lya_crocodile` for the CROCODILE folder layout), ``sim`` is the simulation of interest, and ``##`` is the snapshot number (for snapshot numbers 0 through 9, a 0 must pad the front). For example ``IllustrisTNG/1P_1_n5/SPECTRA_001/Lya-spectra.hdf5`` is the Lyman-alpha spectra for the IllustrisTNG suite ``1P_1_n5`` simulation at redshift 5.

The easiest way to read the data is using the same code that generated the spectra; see the `Fake Spectra <https://github.com/sbird/fake_spectra>`_ GitHub for instructions on how to install it. The data can then be read as follows:

.. code::  python

   from fake_spectra.plot_spectra import PlottingSpectra

   # We use their plotting routine to read in the data.
   fs = PlottingSpectra(num=1, base="suite/sim", savefile="Lya-spectra.hdf5", label="My label")

   # num       the simulation snapshot number as an integer (you should not pad numbers 0 through 9 for num)
   # base      the directory that the SPECTRA_0## directory is located in
   # savefile  the name of the spectra file (they are all "Lya-spectra.hdf5")
   # label     an identifier for your spectra (this is usually unimportant)

It is important to note that when given the information above, the code is looking for ``base/SPECTRA_0num/savefile`` (where ``num`` is padded automatically with a 0 by the code if num is 0 through 9). Because of this the user is cautioned to ensure that the spectra file remains in a directory called ``SPECTRA_0num``. This will not be a problem unless you restructure the snapshot data after download or downloaded just the spectra file.

Once the data is loaded in, the user can retrieve optical depths for one or all of the spectral lines in the file:

.. code::  python

   from fake_spectra.plot_spectra import PlottingSpectra
   import numpy as np

   # Loading in spectra for the IllustrisTNG suite, 1P_4_3 simulation, and snapshot 001.
   fs = PlottingSpectra(num=1, base="IllustrisTNG/1P_4_3", savefile="Lya-spectra.hdf5", label="My label")

   # To retrieve optical depths for all 5000 spectral lines:
   taus = fs.get_tau("H", 1, 1215)
   # The arguments entered above correspond to hydrogen Lyman-alpha. Changing these would result in errors.

   # To retrieve optical depths for a single spectral line:
   tau = fs.get_tau("H", 1, 1215, 0)
   # The last argument indicates which line you want tau for. This can be anywhere from 0 to 4999.

   # Flux is proportional to e^-tau:
   flux = np.exp(-tau)

  # To plot flux as a function of relative velocity, calculate the relative velocity array:
   rel_v = ( np.arange(0, np.size(tau)) ) * fs.dvbin

The spectra is available for both the IllustrisTNG and SIMBA suites for all the simulation sets at all redshifts. See the CAMELS data structure documentation for details on available simulations.

.. _lya_crocodile:

CROCODILE
---------

Lyman-:math:`\alpha` spectra are also available for the CROCODILE suite, for the :math:`(50~h^{-1}{\rm Mpc})^3` boxes with :math:`512^3` dark matter particles. They have the same format as the IllustrisTNG L50n512 spectra and can be read with the code shown above. The files are located at

``CROCODILE/L50n512/set/sim/SPECTRA_0##/Lya-spectra.hdf5``

where ``set`` is ``CV``, ``1P`` or ``SB26``. For example, ``CROCODILE/L50n512/CV/CV_0/SPECTRA_044/Lya-spectra.hdf5`` holds the spectra of the first CV simulation at :math:`z=2`.

The available simulations are:

- **CV**: 27 simulations, ``CV_0`` to ``CV_26``.
- **1P**: 101 simulations, named ``1P_pX_Y``, where ``X`` is the index of the parameter that is varied and ``Y`` labels its value (``n`` denotes a negative step). Note the ``p`` before the parameter index, unlike the ``1P_1_n5`` style used in the example above.
- **SB26**: 256 simulations, ``SB26_0`` to ``SB26_255``. ``SB26_71`` and ``SB26_235`` are still running, so for these two simulations only the six snapshots from 014 to 052 (:math:`z=6` to :math:`1.5`) are currently provided.

For every simulation (except the two SB26 simulations noted above) we provide 10 snapshots:

======== ========
Snapshot Redshift
======== ========
014      6.0
018      5.0
024      4.0
032      3.0
044      2.0
052      1.5
060      1.0
074      0.46
082      0.21
090      0.0
======== ========

All sets, including 1P, use snapshot 082. The IllustrisTNG L50n512 1P set uses snapshot 080 instead.

As for IllustrisTNG, each file contains 5,000 sightlines along the :math:`x`-axis of the box, placed at random positions, with pixels of about 1 km/s. The files store the raw optical depths. No rescaling to an observed mean flux has been applied. The main differences from the IllustrisTNG spectra are the following:

- **Neutral hydrogen.** CROCODILE follows non-equilibrium primordial chemistry with Grackle, under the Haardt & Madau (2012) UV background. The neutral hydrogen density used for the spectra is taken directly from the non-equilibrium HI fraction of each gas particle, :math:`\rho_{\rm HI} = x_{\rm HI}\,(1-Z)\,\rho`, where :math:`x_{\rm HI}` is the Grackle HI mass fraction of the metal-free gas, :math:`Z` is the gas metallicity and :math:`\rho` is the gas density. It is not recomputed assuming photoionization equilibrium.
- **Smoothing kernel.** CROCODILE is an SPH code (Osaka-GADGET4). The gas particles were deposited onto the sightlines with the cubic spline SPH kernel, which is the default of ``fake_spectra`` for Gadget snapshots.
- **Mean flux.** Because of the different galaxy formation model and thermal history, the raw mean transmitted flux differs from that of IllustrisTNG. For example, it is about 0.71 for ``CV_0`` at :math:`z=2`, compared with about 0.81 for the IllustrisTNG ``CV_0``. Users who want to compare with observations should rescale the optical depths to the observed mean flux at each redshift.
- **Cosmology.** The header of each file stores the box size (50,000 kpc/h), :math:`h=0.6711` and the value of :math:`\Omega_{\rm m}` of that simulation.

Additional spectra samples can be calculated for the simulations using the `Fake Spectra <https://github.com/sbird/fake_spectra>`_ code; the code also has an assortment of useful plotting methods, see the documentation for further details.
