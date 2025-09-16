# September 2025 [0.11.0]

Welcome to the August 2025 release of `geolysis`. `geolysis` **0.10.4** is a
beta release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Added `bearing_capacity_results` to bearing capacity calculatiions which
  returns a dictionary of all the intermediate calculated values used in the
  calculation.

## Thank You

Last but certainly not least, a big *Thank You* to all the contributors of
`geolysis`.

# August 2025 [0.10.0]

Welcome to the August 2025 release of `geolysis`. `geolysis` **0.10.0** is a
beta release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.11
- Python 3.12

## Summary - Release Highlights

- The function argument validation logic was outsourced to
  [func-validator](https://pypi.org/project/func-validator/)
- Created two separate function decorators, `create_aashto_classifier` and
  `create_uscs_classifier` to classify soils according to `AASHTO` and `USCS`
  classification systems respectively.

## Thank You

Last but certainly not least, a big *Thank You* to all the contributors of
`geolysis`.

# May 2025 [0.9.0]

Welcome to the May 2025 release of `geolysis`. `geolysis` **0.9.0** is a beta 
release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Changed class name from `FoundationSize` to `Foundation` in the  
  `geolysis.foundation` module because `FoundationSize` was not very 
  descriptive of the class's purpose.

## Thank You

Last but certainly not least, a big *Thank You* to all the contributors of
`geolysis`.

# May 2025 [0.8.0]

Welcome to the May 2025 release of ``geolysis``. ``geolysis`` **0.8.0**
is a beta release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Redesigned the error system used in `geolysis`.

## Thank You

Last but certainly not least, a big _Thank You_ to all the contributors of
`geolysis`.

# Apr 2025 [0.7.0]

Welcome to the April 2025 release of `geolysis`. `geolysis` **0.7.0** is a beta 
release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Redesigned `geolysis.spt.SPTNDesign` class. This class provides
  a new `method` parameter which indicates the type of SPT N-design
  calculation to use.

## Thank You

Last but certainly not least, a big _Thank You_ to all the contributors of
`geolysis`.

# Apr 2025 [0.6.0]

Welcome to the April 2025 release of `geolysis`. `geolysis` **0.6.0** is a beta 
release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Removed `create_spt_correction` factory function.
- Added `geolysis.spt.create_overburden_pressure_correction` factory function.

## Thank You

Last but certainly not least, a big _Thank You_ to all the contributors of
`geolysis`.

# Mar 2025 [0.5.0]

Welcome to the March 2025 release of `geolysis`. `geolysis` **0.5.0** is a beta 
release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.10
- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Added `foundation_type` parameter to `geolysis.foundation.FoundationSize`
- Added `geolysis.spt.create_spt_correction` factory function for creating
  SPT Corrections.
- Deprecated and removed `corrected_spt_n_value` method from 
  `geolysis.spt.EnergyCorrection` class, use
  `geolysis.spt.EnergyCorrection.standardized_spt_n_value`
- Changed enum name from `CLF_TYPE` to `ClfType`
- Changed enum name from `ABC_TYPE` to `ABCType`
- Changed enum name from `ABC_TYPE` to `UBCType`
- Improved the documentation of all public objects.

## Thank You

Last but certainly not least, a big _Thank You_ to all the contributors of
`geolysis`.

# Mar 2025 [0.4.4]

Welcome to the March 2025 release of `geolysis`. `geolysis` **0.4.4** is a beta 
release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.10
- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Fixed subpackage import issues.

## Thank You

Last but certainly not least, a big _Thank You_ to all the contributors of
`geolysis`.

# Mar 2025 [0.4.3]

Welcome to the March 2025 release of `geolysis`. `geolysis` **0.4.3** is a beta 
release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.10
- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Improved the docstrings for all public objects.
- Parameter name for `geolysis.spt.DilatancyCorrection` was changed
  from `std_spt_n_value` to `corr_spt_n_value`.

## Thank You

Last but certainly not least, a big _Thank You_ to all the contributors of
`geolysis`.

# Feb 2025 [0.4.2]

Welcome to the February 2025 release of `geolysis`. `geolysis` **0.4.2** is a 
beta release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.10
- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Improved API interface from version 0.3.0 to 0.4.2
- Removed unit property added to classes in 0.3.0
- Added factory functions for creating complex classes.

## Thank You

Last but certainly not least, a big _Thank You_ to all the contributors of 
`geolysis`.

# May 2024 [0.3.0]

**_This version has been deprecated and is not recommended
for use in any project._**

Welcome to the May 2024 release of `geolysis`. `geolysis` **0.3.0** is an alpha 
release version.

## Python Versions Supported

The Python versions supported are:

- Python 3.10
- Python 3.11
- Python 3.12

## Summary - Release Highlights

- The overall API has changed from version `0.2.0` to `0.3.0`. 
- All the features available in 0.2.0 are still available in the 0.3.0 release, 
  but the API for accessing them has changed.
- A unit property has been added to classes that return the unit of the value
  been returned from the class method.

## New Features

- There were no new updates in the 0.3.0 release. All features
  available in version 0.2.0 has been deprecated and removed.

## Thank You

Last but certainly not least, a big *Thank You* to all the contributors of 
`geolysis`.

# February 2024 [0.2.0]

**_This version has been deprecated and is not recommended  for use in any 
project._**

Welcome to the February 2024 and the first release of `geolysis`. `geolysis` 
**0.2.0** is a **pre-release** version.

## Python Versions Supported

The Python versions supported are:

- Python 3.10
- Python 3.11
- Python 3.12

## Summary - Release Highlights

- Soil classification (`AASHTO`, `USCS`)
- Standard Penetration Test corrections and analysis (`Energy Correction`,
  `Overburden Pressure Corrections`, `Dilatancy Correction`, `SPT N-Design`)
- Allowable Bearing Capacity Analysis (`Bowles (1997)`, `Meyerhof (1956)`,
  `Terzaghi (1948)`)
- Estimating soil parameters (`Soil Unit Weight`, `Compression Index`,
  `Internal Angle of Friction`, `Undrained Shear Strength`)

## Contributors

- Patrick Boateng

## Thank You

Last but certainly not least, a big _Thank You_ to all the contributors of 
`geolysis`.



