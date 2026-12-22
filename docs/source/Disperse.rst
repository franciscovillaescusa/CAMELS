.. _disperse_filaments:

DisPerSE filaments
==================

The ``Disperse`` folder contains the cosmic-web skeletons (critical points and filaments) identified with the `DisPerSE <https://www.iap.fr/useriap/sousbie/web/html/indexd41d.html>`_ code. For each simulation we provide the skeleton at redshift 0 (snapshot 090).

Method
------

The skeletons are computed from the dark matter distribution only, also for the hydrodynamic simulations:

1. The dark matter particles (``PartType1``) are deposited onto a regular grid with an SPH-like kernel (32 neighbours) to obtain the dark matter density field, in units of :math:`M_\odot\,h^2\,{\rm kpc}^{-3}`.
2. The field is smoothed with a Gaussian kernel of width ``S`` grid cells.
3. ``mse`` from DisPerSE extracts the Morse-Smale complex of the smoothed field in a periodic box, keeping only features above a persistence cut ``c``, given in the same absolute density units.
4. The skeleton is smoothed once along the filaments (``skelconv -breakdown -smooth 1``) and converted to HDF5.

Each run is provided for four combinations of smoothing and persistence cut:

=================== =========== ================
Setting             Smoothing   Persistence cut
=================== =========== ================
``S-01_c4e+03``     1 cell      4000
``S-01_c5e+03``     1 cell      5000
``S-02_c1e+03``     2 cells     1000
``S-02_c500``       2 cells     500
=================== =========== ================

Larger smoothing and larger persistence cuts keep only the most prominent filaments.

Organization
------------

The files are located at

``Suite/Box/set/sim/massgrid-disperse_G-N_S-0s_cX-output_file_090.hdf5``

where ``Suite`` is the simulation suite (e.g. ``IllustrisTNG``, ``SIMBA``, ``Astrid``, ``Swift-EAGLE``, ``CROCODILE``, or their N-body counterparts such as ``IllustrisTNG_DM``), ``Box`` is ``L25n256`` or ``L50n512``, ``set`` is the simulation set (``CV``, ``1P``, ``LH``, ``SB28``, ...), ``sim`` is the simulation name, ``N`` is the number of grid cells per dimension, and ``S-0s_cX`` is the setting from the table above. For example, ``IllustrisTNG/L25n256/CV/CV_0/massgrid-disperse_G-256_S-02_c500-output_file_090.hdf5``.

The original DisPerSE ASCII outputs (``.NDskl``, ``.segs`` and ``.crits`` files) are in the ``skelconv_files`` folder, with the same ``Suite/Box/set/sim`` structure.

HDF5 file content
-----------------

Each HDF5 file contains two main groups. Positions and lengths are in comoving :math:`h^{-1}{\rm kpc}`.

``critical_points`` has one entry per critical point, with datasets such as:

- ``position_x``, ``position_y``, ``position_z``: position of the critical point.
- ``type``: Morse index of the critical point (0 = minimum, 1 and 2 = saddle points, 3 = maximum).
- ``field_value`` and ``log_field_value``: density at the critical point.
- ``persistence``, ``persistence_ratio``, ``persistence_nsigmas``, ``persistence_pair``, ``pairID``: persistence of the critical point and the critical point it is paired with.
- ``nfil``: number of filaments attached to the critical point. The group ``critical_points/filaments/critical_point_i/filament_j`` gives, for each of them, the filament index (``filId``) and the critical point at its other end (``destId``).
- ``closest_halo_index`` and ``closest_halo_distance``: index of the closest subhalo in the SUBFIND catalogue of the same simulation and snapshot (``Subhalo`` arrays of ``fof_subhalo_tab_090.hdf5``), and its distance.

``filaments`` has one entry per filament, with datasets such as:

- ``CP1_index`` and ``CP2_index``: indices of the two critical points at the ends of the filament.
- ``length``: length of the filament.
- ``nSamp``: number of points sampling the filament. The positions of these points are stored in ``filaments/sampling_points/filament_i``, as an array of shape ``(nSamp, 3)``.
- ``field_value`` and ``log_field_value``: density along the filament.
- ``orientation`` and ``type``.

The files can be read with ``h5py``:

.. code:: python

   import h5py

   f = h5py.File("IllustrisTNG/L25n256/CV/CV_0/massgrid-disperse_G-256_S-02_c500-output_file_090.hdf5", "r")

   # positions and types of the critical points
   x = f["critical_points/position_x"][:]
   cp_type = f["critical_points/type"][:]

   # length of the filaments, and the points sampling the first one
   length = f["filaments/length"][:]
   points = f["filaments/sampling_points/filament_0"][:]   # shape (nSamp, 3)

   f.close()

.. _disperse_crocodile:

CROCODILE
---------

DisPerSE skeletons are available for the CROCODILE hydrodynamic simulations in both box sizes:

========== ===== ===== =====
Box        CV    1P    SB26
========== ===== ===== =====
L25n256    27    127   128
L50n512    27    101   254
========== ===== ===== =====

``SB26_71`` and ``SB26_235`` are missing from the L50n512 SB26 set, because these two simulations are still running and have not reached redshift 0 yet. CROCODILE_DM skeletons are not provided.

The CROCODILE skeletons follow the method above with the following differences:

- The L50n512 boxes use a :math:`512^3` grid (``G-512``), so the cell size (:math:`97.7~h^{-1}{\rm kpc}`) is the same as for the :math:`256^3` grid of the L25n256 boxes. With a smoothing and a persistence cut given in cells and in density units, the four settings therefore mean the same thing in both box sizes.
- ``closest_halo_index`` and ``closest_halo_distance`` are computed with periodic boundary conditions.
- The files have no ``header`` group. Instead, the root of the file stores the attributes ``BoxSize`` (in :math:`h^{-1}{\rm kpc}`), ``Grid`` (number of cells per dimension), ``HaloMatch`` and ``Units``. The cosmological and astrophysical parameters of each simulation are listed in the CROCODILE parameter files described in :ref:`sims_description`.
