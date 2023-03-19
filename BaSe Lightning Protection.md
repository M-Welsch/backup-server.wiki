for [[BaSe Hardware rev4]]

![[Pasted image 20230319200919.png|500]]

1. creepance over ASA frame
2. high voltage passes through power ordata grid, [[BaSe_PWR]], Motor, Spindle and strikes over to carrage USB connector.
	- the distance is about 10mm. That would protect the connector to 30kV. Sources (which ones?) say that 8kV protection is enough. EMC standards even find 2kV sufficient for consumer electronics.

## Creepance
as a general rule, a few mm are enough.

## Strike
to guess a required isolation distance here, we would need at least the following
- voltage to be expected on the spindle
	- electrical resistance between spindle and data or power grid. This depends on
		- (insolation) resistance of all our circuitry between motor's rotor and the power or network jack.
		- insolation properties of the third-party power supply that powers BaSe
		- wiring of the house
		- wiring of the grids outside the house
- humidity, temperature and pressure of the air => insulation resistance of the air

most of these are very difficult if not impossible to guess. Given that
- standards say 2kV and experienced people say 8kV
- dielectric strengh of air is about 3kV/mm
- we need about 3mm of distance between the spinde and connector.
- we have 10mm

Therefore protection against lighting should be given