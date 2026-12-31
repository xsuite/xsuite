===============
Reference guide
===============

.. contents:: Table of Contents
    :depth: 3


Settings (``xt.settings``)
==========================

The ``xt.settings`` object controls process-wide Xsuite behavior, with an
equivalent environment variable available for each setting.

.. autodata:: xtrack.settings
    :no-value:


Beam elements (xtrack)
======================

Marker
------

.. autoclass:: xtrack.Marker
    :members:
    :member-order: bysource

Drift
-----

.. autoclass:: xtrack.Drift
    :members:
    :member-order: bysource

Bend
----

.. autoclass:: xtrack.Bend
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

.. figure:: ./physics_manual/figures/sbend_edge_definition.png
    :align: center
    :width: 70%

    Sector bend (figure from MAD-X manual).

.. list-table:: Naming convention
   :header-rows: 1
   :align: center

   * - Symbol
     - Xsuite attribute name
   * - :math:`L`
     - ``length``
   * - :math:`\alpha`
     - ``angle``
   * - :math:`h = 1/\rho`
     - ``angle / length``
   * - :math:`e_1`
     - ``edge_entry_angle``
   * - :math:`e_2`
     - ``edge_exit_angle``

RBend
-----

.. autoclass:: xtrack.RBend
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

.. figure:: ./physics_manual/figures/rbend.png
    :align: center
    :width: 80%

    Rectangular bend with arbitrary face angles and arbitrary placement with respect to
    the reference trajectory.


.. list-table:: Naming convention
   :header-rows: 1
   :align: center

   * - Symbol
     - Xsuite attribute name
   * - :math:`L_\text{straight}`
     - ``length_straight``
   * - :math:`L_\text{curv}`
     - ``length`` (read-only, computed internally)
   * - :math:`\alpha = \alpha_\text{in} + \alpha_\text{out}`
     - ``angle``
   * - :math:`\alpha_\text{diff} = \alpha_\text{out} - \alpha_\text{in}`
     - ``rbend_angle_diff``
   * - :math:`x_\text{mid}`
     - ``-rbend_shift`` (+ half of the sagitta if ``rbend_compensate_sagitta`` is ``True``)
   * - :math:`e_1`
     - ``edge_entry_angle``
   * - :math:`e_2`
     - ``edge_exit_angle``

Quadrupole
----------

.. autoclass:: xtrack.Quadrupole
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

Sextupole
---------

.. autoclass:: xtrack.Sextupole
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

Octupole
---------

.. autoclass:: xtrack.Octupole
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

Multipole
---------

.. autoclass:: xtrack.Multipole
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

UniformSolenoid
---------------

.. autoclass:: xtrack.UniformSolenoid
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

VariableSolenoid
----------------

.. autoclass:: xtrack.VariableSolenoid
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

SplineBoris
-----------

.. autoclass:: xtrack.SplineBoris
    :members:
    :member-order: bysource

The reconstruction of the three-dimensional field from the on-axis field data
is described in the ``Modeling s-dependent magnetic fields`` chapter
of the :doc:`Physics Guide <physicsguide>`.

.. autoclass:: xtrack.Spline4
    :members:
    :member-order: bysource

BFieldExpansion
---------------

.. py:class:: xtrack.BFieldExpansion(length, ksc=None, knc=None, ksolc=None, num_phi='auto', h=0, s_start=0, knl=None, ksl=None, scale_polynomial=1.0, k0=0.0, k1=0.0, k2=0.0, k3=0.0, k0s=0.0, k1s=0.0, k2s=0.0, k3s=0.0, integrator='rk4', num_integration_steps=10, pkin_const=False, **kwargs)

    Thick magnetic-field expansion in a straight or curved reference frame,
    tracked with RK4 or, in straight geometry, spatial Boris integration.

    :param float length: Path length along the reference trajectory, in metres.
    :param ksc: Skew coefficient matrix or list of rows. Entry ``[i, j]``
        multiplies ``s**j`` in the on-axis i-th x derivative of ``Bx/(B rho)``.
        Ragged rows are padded with zeros within this matrix.
    :param knc: Normal coefficient matrix or list of rows, using the same
        convention as ``ksc`` for ``By/(B rho)``. ``knc[i, 0]`` has the same
        normalization and factorial convention as Xtrack's ``k0``, ``k1``,
        ``k2``, and higher-order strengths; these are not integrated strengths.
    :param knl: Additional integrated normal hard-edge strengths. The density
        ``knl[i] / length`` is added to the constant normal profile at order i,
        without modifying ``knc`` or adding extra boundary fringes. Defaults to zero.
    :param ksl: Additional integrated skew hard-edge strengths, analogous to
        ``knl``. Defaults to zero. Nonzero ``knl`` or ``ksl`` requires nonzero
        length. Changing length preserves these integrated inputs.
    :param float k0: Additional uniform normal dipole strength, default zero.
    :param float k1: Additional uniform normal quadrupole strength, default zero.
    :param float k2: Additional uniform normal sextupole strength, default zero.
    :param float k3: Additional uniform normal octupole strength, default zero.
    :param float k0s: Additional uniform skew dipole strength, default zero.
    :param float k1s: Additional uniform skew quadrupole strength, default zero.
    :param float k2s: Additional uniform skew sextupole strength, default zero.
    :param float k3s: Additional uniform skew octupole strength, default zero.
    :param ksolc: One-dimensional array of on-axis ``Bs/(B rho)`` coefficients
        in ascending powers of ``s``. Its length is independent of ``knc`` and
        ``ksc``. Every coefficient is retained; no trailing zero is needed for
        the scalar-potential integral. The suffix ``c`` denotes coefficients.
    :param float scale_polynomial: Multiplier for the polynomial profiles
        ``knc``, ``ksc`` and ``ksolc`` only. Defaults to 1. Uniform scalar
        strengths and integrated ``knl`` and ``ksl`` remain unchanged.
    :param num_phi: Nonnegative integer vertical truncation order, or ``'auto'``
        (default). The automatic order uses the coefficient shapes and
        longitudinal degree to retain the complete straight-field polynomial
        expansion, including the vector potential and later updates to
        initially zero coefficients. Allocation covers the integrated input
        arrays and all scalar strengths through octupole. Curved geometry adds
        two orders to retain all terms through first order in ``h``. Higher-order
        curvature terms require convergence checks with larger explicit orders.
    :param float h: Reference curvature in inverse metres. Zero selects
        straight geometry; curved geometry requires ``abs(h) > 1e-4``. The
        geometry mode is fixed at construction. Default is zero.
    :param str integrator: Fourth-order ``'rk4'`` (default) or second-order
        ``'boris'`` (requires ``h=0``).
    :param int num_integration_steps: Positive number of integration steps.
        Default is 10.
    :param float s_start: Polynomial coordinate at the entrance, in metres.
        Tracking covers ``[s_start, s_start + length]``. Default is zero.
    :param bool pkin_const: Keyword selecting the boundary-momentum convention.
        ``False`` preserves canonical momenta at interfaces; ``True``
        preserves kinetic momenta when changing the vector potential and
        returns to zero transverse vector potential at exit. Default is
        ``False``. Neither option makes RK4 exactly symplectic.

    Coefficients are normalized by the signed reference magnetic rigidity.
    Transverse powers include ``1/i!`` internally; longitudinal powers use
    ``s`` in metres without factorials. Omitted, ``None``, and empty arrays
    remain empty and contribute zero. ``knc`` and ``ksc`` can have independent
    row counts and widths, and ``ksolc``, ``knl``, and ``ksl`` have independent
    lengths. Ragged transverse rows are zero-padded within their own matrix;
    rectangular inputs retain their shapes. No manual padding is needed.

    Array shapes remain fixed after construction. Updates to entries or slices
    rebuild the expansion. ``knl`` and ``ksl`` also accept whole-array assignment
    with the same shape; ``knc``, ``ksc``, and ``ksolc`` cannot be reassigned.
    Scalar strength and ``scale_polynomial`` updates also rebuild the shared field cache.
    Supply the desired array shape at construction when coefficients will be
    set later; explicit zeros retain their storage. Scalar strengths remain
    writable even when all arrays were omitted. The old coefficient name
    ``ksol`` must be replaced with ``ksolc`` in code and saved dictionaries.

    ``num_phi`` stores the resolved integer and is fixed at construction;
    it cannot be a deferred expression. ``integrator`` also requires a literal
    value. Fields are evaluated through
    ``y**num_phi``, with one extra scalar-potential coefficient stored for
    the derivative giving ``By``. Evaluation skips unused orders and degrees,
    with the populated bounds recomputed on coefficient or strength updates.

    ``get_total_knl_ksl()`` adds the scaled profile integrals, scalar
    strengths times length, and the ``knl``/``ksl`` inputs. Line and Twiss
    strength columns use these totals. ``ksoll`` is a read-only one-entry
    array containing the scaled integrated longitudinal profile. In line and
    Twiss tables, the ``ksoll`` column also reports ``ks * length`` for
    ``Solenoid`` and ``UniformSolenoid`` and the endpoint-average strength
    times length for ``VariableSolenoid``. Thick uniform-solenoid slices
    report their own share of the integral.
    ``straight`` and ``angle`` are read-only; the latter is ``length * h``.
    ``ds`` is the read-only ``length / num_integration_steps``.

    ``order`` is the read-only highest polynomial multipole order,
    ``max(knc.shape[0], ksc.shape[0]) - 1``. It describes the allocated profile
    shapes, independent of current nonzero values; scalar and integrated
    strengths may include higher orders. ``na``, ``nb``, and ``deg`` are
    read-only profile row counts and largest input longitudinal degree (zero
    when all profiles are empty).

    ``get_field(x, y, s_local)`` uses the distance from the element entrance
    and evaluates the polynomial at ``s_start + s_local``. The same local
    coordinate convention applies to thick slices. Field evaluation includes
    ``scale_polynomial`` and uses the local element frame, independently of misalignments.
    At the singular curved axis ``1 + h*x = 0``, ``get_field`` raises
    ``ValueError``. Tracking marks the particle lost with state ``-43``.
    Boris uses state ``-44`` when a step has no positive longitudinal momentum.

    Tracking supports the standard Xtrack shifts and rotations, inherited by
    thick slices. See :ref:`misalignment_label` for their definitions.

    Both integrators support spin and synchrotron radiation for the element
    and its thick slices.

.. automethod:: xtrack.BFieldExpansion.from_splines

.. automethod:: xtrack.BFieldExpansion.get_field

.. automethod:: xtrack.BFieldExpansion.get_total_knl_ksl

.. automethod:: xtrack.BFieldExpansion.get_available_integrators

See :doc:`bfield_expansion` for the coefficient and unit conventions,
straight and curved geometry, integration and boundary-momentum settings,
and field evaluation.

BorisSpatialIntegrator
----------------------

.. autoclass:: xtrack.BorisSpatialIntegrator
    :members:
    :member-order: bysource

Cavity
------

.. autoclass:: xtrack.Cavity
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

CrabCavity
----------

.. autoclass:: xtrack.CrabCavity
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

RFMultipole
-----------

.. autoclass:: xtrack.RFMultipole
    :members:
    :member-order: bysource

The definition of the misalignment parameters (``rot_s_rad``,
``rot_s_rad_no_frame``, ``rot_x_rad``, ``rot_y_rad``, ``shift_x``, ``shift_y``, ``shift_s``)
can be found in the :ref:`element misalignment section <misalignment_label>`.

ReferenceEnergyChange
---------------------

.. autoclass:: xtrack.ReferenceEnergyChange
    :members:
    :member-order: bysource

ReferenceEnergyIncrease
-----------------------

.. autoclass:: xtrack.ReferenceEnergyIncrease
    :members:
    :member-order: bysource


Exciter
-------

.. autoclass:: xtrack.Exciter
    :members:
    :member-order: bysource

AC-Dipole
---------
.. autoclass:: xtrack.ACDipole
    :members:
    :member-order: bysource

Elens
-----

.. autoclass:: xtrack.Elens
    :members:
    :member-order: bysource

NonLinearLens
-------------

.. autoclass:: xtrack.NonLinearLens
    :members:
    :member-order: bysource

ElectronCooler
--------------

.. autoclass:: xtrack.ElectronCooler
    :members:
    :member-order: bysource

Wire
----

.. autoclass:: xtrack.Wire
    :members:
    :member-order: bysource

FirstOrderTaylorMap
-------------------

.. autoclass:: xtrack.FirstOrderTaylorMap
    :members:
    :member-order: bysource

SecondOrderTaylorMap
--------------------

.. autoclass:: xtrack.SecondOrderTaylorMap
    :members:
    :member-order: bysource

LineSegmentMap
--------------

.. autoclass:: xtrack.LineSegmentMap
    :members:
    :member-order: bysource

Translation
-----------

.. autoclass:: xtrack.Translation
    :members:
    :member-order: bysource

Rotation
--------
.. autoclass:: xtrack.Rotation
    :members:
    :member-order: bysource

TimeDelay
---------
.. autoclass:: xtrack.TimeDelay
    :members:
    :member-order: bysource

XYShift
-------

.. autoclass:: xtrack.XYShift
    :members:
    :member-order: bysource

SRotation
----------

.. autoclass:: xtrack.SRotation
    :members:
    :member-order: bysource

XRotation
---------

.. autoclass:: xtrack.XRotation
    :members:
    :member-order: bysource

YRotation
---------

.. autoclass:: xtrack.YRotation
    :members:
    :member-order: bysource

ZetaShift
---------

.. autoclass:: xtrack.ZetaShift
    :members:
    :member-order: bysource


LimitEllipse
------------

.. autoclass:: xtrack.LimitEllipse
    :members:
    :member-order: bysource

LimitRect
---------

.. autoclass:: xtrack.LimitRect
    :members:
    :member-order: bysource

LimitRectEllipse
----------------

.. autoclass:: xtrack.LimitRectEllipse
    :members:
    :member-order: bysource

LimitRacetrack
--------------

.. autoclass:: xtrack.LimitRacetrack
    :members:
    :member-order: bysource

LimitPolygon
------------

.. autoclass:: xtrack.LimitPolygon
    :members:
    :member-order: bysource

LongitudinalLimitRect
---------------------

.. autoclass:: xtrack.LongitudinalLimitRect
    :members:
    :member-order: bysource

ParticlesMonitor
----------------

.. autoclass:: xtrack.ParticlesMonitor
    :members:
    :member-order: bysource

LastTurnsMonitor
----------------

.. autoclass:: xtrack.LastTurnsMonitor
    :members:
    :member-order: bysource

BeamPositionMonitor
-------------------

.. autoclass:: xtrack.BeamPositionMonitor
    :members:
    :member-order: bysource

BeamProfileMonitor
------------------

.. autoclass:: xtrack.BeamProfileMonitor
    :members:
    :member-order: bysource

BeamSizeMonitor
----------------

.. autoclass:: xtrack.BeamSizeMonitor
    :members:
    :member-order: bysource

.. _beamstatsmonitor-api-reference:

BeamStatsMonitor
----------------

See also: :ref:`Beam Statistics Monitor <beam-statistics-monitor>` in the
User's guide.

.. autoclass:: xtrack.BeamStatsMonitor
    :members:
    :member-order: bysource



Beam elements (xfields)
=======================


Beam-beam Bi-Gaussian 2D
------------------------

.. autoclass:: xfields.BeamBeamBiGaussian2D
    :members:
    :member-order: bysource

Beam-beam rigid-bunch Bi-Gaussian 2D
------------------------------------

.. autoclass:: xfields.BeamBeamBiGaussianRigidBunch2D
    :members:
    :member-order: bysource

Beam-beam Bi-Gaussian 3D
------------------------

.. autoclass:: xfields.BeamBeamBiGaussian3D
    :members:
    :member-order: bysource

Beam-beam PIC 3D
----------------

.. autoclass:: xfields.BeamBeamPIC3D
    :members:
    :member-order: bysource

Beam-beam longitudinal slicer
-----------------------------

.. autoclass:: xfields.TempSlicer
    :members:
    :member-order: bysource

Space Charge Bi-Gaussian
------------------------

.. autoclass:: xfields.SpaceChargeBiGaussian
    :members:
    :member-order: bysource

Space Charge 3D
---------------

.. autoclass:: xfields.SpaceCharge3D
    :members:
    :member-order: bysource

Intra-Beam Scattering Kicks
---------------------------

.. autoclass:: xfields.IBSAnalyticalKick
    :members:
    :member-order: bysourcef

.. autoclass:: xfields.IBSKineticKick
    :members:
    :member-order: bysource

Touschek Scattering
-------------------

.. autoclass:: xfields.TouschekMarker
    :members:
    :member-order: bysource

.. autoclass:: xfields.TouschekGenerator
    :members:
    :member-order: bysource

.. autoclass:: xfields.TouschekResult
    :members:
    :member-order: bysource

.. _xwakes_section:

Beam elements (xwakes)
======================

See also the :ref:`Xwakes section <xwakes_user_guide_section>` in User's guide.

.. include:: wakedefs.rst

WakeResonator
-------------

.. autoclass:: xwakes.WakeResonator
    :members:
    :member-order: bysource

WakeThickResistiveWall
----------------------

.. autoclass:: xwakes.WakeThickResistiveWall
    :members:
    :member-order: bysource

WakeFromTable
-------------

.. autoclass:: xwakes.WakeFromTable
    :members:
    :member-order: bysource

Wake
----

.. autoclass:: xwakes.Wake
    :members:
    :member-order: bysource

Utilities
---------

.. autofunction:: xwakes.read_headtail_file

.. _misalignment_label:

Element misalignment
====================

Most Xsuite beam elements support misalignments. The different misalignment
parameters are defined as illustrated in the following table and figures.

See also the :ref:`misalignment section <misalignment_example_label>` in User's guide.

.. list-table:: Naming convention
   :header-rows: 1
   :align: center

   * - Symbol
     - Xsuite attribute name
   * - :math:`\Delta s_\text{anchor}`
     - ``rot_shift_anchor``
   * - :math:`\Delta \psi`
     - ``rot_s_rad`` or ``rot_s_rad_no_frame``
   * - :math:`\Delta \theta`
     - ``rot_y_rad``
   * - :math:`\Delta \phi`
     - ``rot_x_rad``
   * - :math:`\Delta x`
     - ``shift_x``
   * - :math:`\Delta y`
     - ``shift_y``
   * - :math:`\Delta s`
     - ``shift_s``


.. figure:: ./physics_manual/figures/align_roll.png
    :align: center
    :width: 50%

    Misalignment in the x-y plane.

.. figure:: ./physics_manual/figures/align_yaw.png
    :align: center
    :width: 70%

    Misalignment in the s-x plane.

.. figure:: ./physics_manual/figures/align_pitch.png
    :align: center
    :width: 70%

    Misalignment in the s-y plane.


.. _environment-api-reference:

xtrack.Environment class
========================

The Xsuite environment manages variables and elements that can be shared by
different lines and can be used to create elements and line objects. See
:ref:`Xsuite environment <environment-user-guide>` in the User's guide for
tutorial examples.

.. contents::
    :depth: 2
    :local:

.. include:: environment_api.rst

Environment containers
----------------------

.. autoclass:: xtrack.environment.EnvVars
    :members:
    :member-order: bysource

.. autoclass:: xtrack.environment.EnvElements
    :members:
    :member-order: bysource

.. autoclass:: xtrack.environment.EnvParticles
    :members:
    :member-order: bysource

.. autoclass:: xtrack.environment.EnvLines
    :members:
    :member-order: bysource

.. autoclass:: xtrack.environment.EnvRef
    :members:
    :member-order: bysource

.. autoclass:: xtrack.environment.EnvParticleRef
    :members:
    :member-order: bysource

.. autoclass:: xtrack.environment.EnvXfields
    :members:
    :member-order: bysource

.. _varstable-api-reference:

VarsTable
~~~~~~~~~

The :class:`xtrack.environment.VarsTable` class is the table returned by
environment variable table methods such as ``env.vars.get_table()``.

See :doc:`Working with tables <tables>` in the User's guide for an overview
of the features offered by Table objects.

.. autoclass:: xtrack.environment.VarsTable
    :members:
    :inherited-members:
    :member-order: alphabetical

Line composition
----------------

.. autoclass:: xtrack.Composer
    :members:
    :member-order: bysource

.. autoclass:: xtrack.Place
    :members:
    :member-order: bysource

.. _line-api-reference:

xtrack.Line class
=================

The Xsuite ``Line`` class represents an ordered sequence of beam elements used
for tracking, optics calculations, matching, and lattice manipulation. A line
stores the sequence of element names and resolves them in its associated
environment, available as ``line.env``. The environment owns the named elements,
variables, particles, and other lines that can be shared across lattice
descriptions.

A line can be in normal mode or in compose mode, as indicated by ``line.mode``.
In compose mode, elements are placed with ``line.place(...)`` and
``line.new(...)`` by their longitudinal position and/or relative to each other;
the line is resolved later with ``line.end_compose()``.

For most new lattices it is convenient to create an
:class:`xtrack.Environment` and build lines with ``env.new_line(...)``. The
``Line`` constructor can also be used directly when the element objects and
their order are already available. See :ref:`Lines <line-user-guide>` in the
User's guide for tutorial examples on building and inspecting lines.

.. contents::
    :depth: 2
    :local:

.. include:: line_api.rst

Line containers
---------------

.. autoclass:: xcoll.line_tools.XcollLineAPI
    :members:
    :member-order: bysource

.. autoclass:: xcoll.line_tools.XcollScatteringAPI
    :members:
    :inherited-members:
    :member-order: bysource

.. autoclass:: xcoll.line_tools.XcollCollimatorAPI
    :members:
    :inherited-members:
    :member-order: bysource

.. autoclass:: xpart.line_tools.XpartLineAPI
    :members:
    :member-order: bysource

.. _linetable-api-reference:

LineTable class
---------------

The :class:`xtrack.line.LineTable` class is the table returned by
:meth:`xtrack.Line.get_table`.

See :doc:`Working with tables <tables>` in the User's guide for an overview
of the features offered by Table objects.

.. autoclass:: xtrack.line.LineTable
    :members:
    :inherited-members:
    :member-order: alphabetical

.. _line-aperture-api-reference:

xt.LineAperture class
=====================

The :class:`xtrack.LineAperture` object accessed through ``line.aperture`` owns
the pipe placements and survey snapshot for a line. It provides aperture
cross-sections, beam envelopes, clearance calculations, and visualisations.
Profiles and pipes are defined in the environment's :class:`xtrack.EnvAperture`.
See :doc:`aperture` for a worked example.

.. autoclass:: xtrack.LineAperture

.. contents::
    :depth: 2
    :local:

.. include:: aperture_api.rst

Construction and model lifecycle
--------------------------------

Profiles and pipes are defined through ``env.aperture``. The following methods
install those pipes on the line and manage the survey snapshot and derived geometry.

.. automethod:: xtrack.LineAperture.place_pipe

.. automethod:: xtrack.LineAperture.build_model

.. automethod:: xtrack.LineAperture.discard_model

.. autoproperty:: xtrack.LineAperture.is_built

.. _env-aperture-api-reference:

xt.EnvAperture class
====================

The :class:`xtrack.EnvAperture` object accessed through ``env.aperture`` owns
named profiles and pipes, which can be shared by multiple lines in an environment.
Use ``new_profile`` and ``new_pipe`` to define the geometry, and
``line.aperture.place_pipe`` to install a pipe along a line's survey.

.. autoclass:: xtrack.EnvAperture

.. contents::
    :depth: 2
    :local:

.. include:: env_aperture_api.rst

.. _track_method_label:

Track
=====
See also: :doc:`Single particle tracking <singlepart>`,
:doc:`Tracking with collective elements <collective>`.

.. automethod:: xtrack.Line.track


.. _twiss_method_label:
.. _twiss-api-reference:

Twiss
=====

See also: :ref:`Twiss <twiss-user-guide>` in the User's guide.

.. automethod:: xtrack.Line.twiss

.. _twisstable-api-reference:

TwissTable class
----------------

The :class:`xtrack.TwissTable` class is the table returned by
:meth:`xtrack.Line.twiss`.

See :doc:`Working with tables <tables>` in the User's guide for an overview
of the features offered by Table objects.

.. autoclass:: xtrack.TwissTable
    :members:
    :inherited-members:
    :member-order: alphabetical

.. _survey_method_label:
.. _survey-api-reference:

Survey
======

See also: :ref:`Survey <survey-user-guide>` and
:doc:`Working with tables <tables>` in the User's guide.

.. automethod:: xtrack.Line.survey

.. _surveytable-api-reference:

SurveyTable class
-----------------

The :class:`xtrack.survey.SurveyTable` class is the table returned by
:meth:`xtrack.Line.survey`.

See :doc:`Working with tables <tables>` in the User's guide for an overview
of the features offered by Table objects.

.. autoclass:: xtrack.survey.SurveyTable
    :members:
    :inherited-members:
    :member-order: alphabetical

.. _frame-api-reference:

Frame class
-----------

The :class:`xtrack.Frame` class represents a local survey reference frame. Its
homogeneous transformation matrix maps local ``(x, y, s)`` coordinates to
global ``(X, Y, Z)`` coordinates. Translation, rotation, and arc methods
update the frame in place and return it, allowing transformations to be
chained.

.. autoclass:: xtrack.Frame
    :members:
    :special-members: __matmul__
    :member-order: bysource

Match
=====

See also: :doc:`Match <match>` and :ref:`Create new knobs by matching
<match-knob-user-guide>` in the User's guide.

.. automethod:: xtrack.Line.match

.. _line-match-knob-api-reference:

.. automethod:: xtrack.Line.match_knob

.. _knob-optimizer-api-reference:

.. autoclass:: xtrack.match.KnobOptimizer
    :members:
    :member-order: bysource

.. _optimize-api-reference:

.. autoclass:: xdeps.Optimize
    :members:
    :member-order: bysource


.. _vary_target_label:

Vary and Target
---------------

.. autoclass:: xtrack.Vary
    :members:
    :member-order: bysource

.. autoclass:: xtrack.VaryList
    :members:
    :member-order: bysource

.. autoclass:: xtrack.Target
    :members:
    :member-order: bysource

.. autoclass:: xtrack.TargetSet
    :members:
    :member-order: bysource

.. autoclass:: xtrack.TargetRelPhaseAdvance
    :members:
    :member-order: bysource


.. _trajectory-correction-api-reference:

Trajectory correction
=====================

See :ref:`Closed orbit and trajectory correction
<trajectory-correction-user-guide>` in the User's guide for examples.

.. autoclass:: xtrack.TrajectoryCorrection
    :members:
    :member-order: bysource


.. _build_particles_method_label:

Build particles
===============

See also: :doc:`Working with Particles objects <particlesmanip>`.

.. automethod:: xtrack.Line.build_particles


Particles class
===============

Xsuite Particles classes, including the default xtrack.Particles class, expose
the API described in the following (for more info on how to manipulate Particles
objects, see the :doc:`Particles section in the user's guide <particlesmanip>`).


.. autoclass:: xtrack.Particles
    :members:
    :inherited-members:
    :member-order: bysource


ParticlesTpsa class
===================

.. warning::

    ``xtrack.ParticlesTpsa`` is experimental. Its API may change, and it may
    still contain bugs.

``ParticlesTpsa`` represents a single 6D truncated-power-series map for TPSA
tracking. Construct it with the same reference-particle arguments as
``xtrack.Particles``. Coordinates passed at construction set the constant parts
around which the initial identity map is expanded:

.. code-block:: pycon

    >>> particles = xt.ParticlesTpsa(
    ...     order=2,
    ...     x=1e-4,
    ...     px=2e-5,
    ...     p0c=7e12,
    ...     mass0=xt.PROTON_MASS_EV,
    ... )
    >>> type(particles.x)
    <class 'madng_tpsa.tpsa.Tpsa'>
    >>> particles.x.format()
    '0.0001 + x'
    >>> particles.y.format()
    'y'

The coordinate series are available as ``particles.x``, ``particles.px``,
``particles.y``, ``particles.py``, ``particles.zeta``, and ``particles.delta``.

.. autoclass:: xtrack.ParticlesTpsa
    :members:
    :member-order: bysource


Generation of particles distributions
=====================================

See also :doc:`Particles section in the user's guide <particlesmanip>`.

Gaussian bunch generation (6D)
------------------------------

.. autofunction:: xpart.generate_matched_gaussian_bunch

Longitudinal coordinates generation
-----------------------------------

.. autofunction:: xpart.generate_longitudinal_coordinates

Normalized transverse coordinates generation
--------------------------------------------

Gaussian
~~~~~~~~

.. autofunction:: xpart.generate_2D_gaussian

Polar grid
~~~~~~~~~~

.. autofunction:: xpart.generate_2D_polar_grid

Uniform circular sector
~~~~~~~~~~~~~~~~~~~~~~~

.. autofunction:: xpart.generate_2D_uniform_circular_sector

Pencil
~~~~~~

.. autofunction:: xpart.generate_2D_pencil

.. autofunction:: xpart.generate_2D_pencil_with_absolute_cut

.. _table-api-reference:

Table class
===========

The :class:`xtrack.Table` class is the base table used by xtrack table outputs
and provides selection, display, and serialization helpers. Row and column
selection is available through the inherited :attr:`~xdeps.Table.rows` and
:attr:`~xdeps.Table.cols` accessors.

See :ref:`Working with tables <tables-user-guide>` in the User's guide for
tutorial examples.

.. autoclass:: xtrack.Table
    :members:
    :inherited-members:
    :member-order: alphabetical

Table subclasses
----------------

The following xtrack table classes inherit from :class:`xtrack.Table`:

- :class:`xtrack.environment.VarsTable`
- :class:`xtrack.line.LineTable`
- :class:`xtrack.TwissTable`
- :class:`xtrack.survey.SurveyTable`

Table row and column accessors
------------------------------

The :attr:`xtrack.Table.rows` and :attr:`xtrack.Table.cols` properties return
accessor objects exposing row-selection and column-selection helpers.

.. autoclass:: xdeps.table._RowView
    :members:
    :member-order: alphabetical

.. autoclass:: xdeps.table._ColView
    :members:
    :member-order: alphabetical

CPU and GPU contexts
====================

See also :doc:`Getting Started Guide <singlepart>`

Xsuite supports different platforms allowing the exploitation of different kinds of hardware (CPUs and GPUs).
A context is initialized by instantiating objects from one of the context classes available in Xobjects, which is then passed to the other Xsuite components (see example in :doc:`Getting Started Guide <gettingstarted>`).
Contexts are interchangeable as they expose the same API.
Custom kernel functions can be added to the contexts. General source code with annotations can be provided to define the kernels, which is then automatically specialized for the chosen platform (see :doc:`dedicated section <autogeneration>`).

Three contexts are presently available:

 - The :ref:`Cupy context<cupy_context>`, based on `cupy`_-`cuda`_ to run on NVIDIA GPUs
 - The :ref:`Pyopencl context<pyopencl_context>`, based on `PyOpenCL`_, to run on CPUs or GPUs through the PyOpenCL library.
 - The :ref:`CPU context<cpu_context>`, to use conventional CPUs

The corresponding API is described in the following subsections.

.. _cupy: https://cupy.dev
.. _cuda: https://developer.nvidia.com/cuda-zone
.. _PyOpenCL: https://documen.tician.de/pyopencl/


.. _cupy_context:

Cupy context
-------------

.. autoclass:: xobjects.ContextCupy
    :members:
    :member-order: bysource
    :inherited-members:

.. _pyopencl_context:

PyOpenCL context
----------------
.. autoclass:: xobjects.ContextPyopencl
    :members:
    :member-order: bysource
    :inherited-members:


.. _cpu_context:

CPU context
-----------

.. autoclass:: xobjects.ContextCpu
    :members:
    :member-order: bysource
    :inherited-members:

Configuration tools
===================

.. _beambeam-configuration-api-reference:

Beam-beam config tools
----------------------

Beam-beam interactions are installed and configured through the Xfields
accessor of an :class:`xtrack.Environment`, available as ``env.xfields``.
The configuration method returns a :class:`xfields.BeamBeamRigidBunchStudy`
when the interactions were installed with ``mode='rigid_bunch'``.

.. automethod:: xfields.XfieldsEnvironmentAPI.install_beambeam_interactions

.. automethod:: xfields.XfieldsEnvironmentAPI.configure_beambeam_interactions

.. automethod:: xfields.XfieldsEnvironmentAPI.apply_filling_pattern

Soft-Gaussian strong-strong configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: xfields.ConfigForUpdateBeamBeamBiGaussian2D

.. autoclass:: xfields.ConfigForUpdateBeamBeamBiGaussian3D

BeamBeamRigidBunchStudy
~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: xfields.BeamBeamRigidBunchStudy
    :members:
    :member-order: bysource

BeamBeamRigidBunchTwiss
~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: xfields.BeamBeamRigidBunchTwiss
    :members:
    :member-order: bysource

BeamBeamRigidBunchSolution
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: xfields.BeamBeamRigidBunchSolution
    :members:
    :member-order: bysource

MultiBunchTwiss
~~~~~~~~~~~~~~~

.. autoclass:: xfields.MultiBunchTwiss
    :members:
    :member-order: bysource

xtrack.MultiSetter class
------------------------

See also: :doc:`Fast lattice changes<fast_lattice_changes>`

.. autoclass:: xtrack.MultiSetter
    :members:
    :member-order: bysource

Space charge configuration
--------------------------

See also: :doc:`Space charge <spacechargeauto>`

.. autofunction:: xfields.install_spacecharge_frozen

.. autofunction:: xfields.replace_spacecharge_with_quasi_frozen

.. autofunction:: xfields.replace_spacecharge_with_PIC

Loss location refinement
------------------------

See also: :doc:`Loss location refinement <collimation>`

.. autoclass:: xtrack.LossLocationRefinement
    :members:
    :member-order: bysource
