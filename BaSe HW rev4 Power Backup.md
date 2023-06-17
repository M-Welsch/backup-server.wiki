[[BaSe Hardware rev4]]

# Concepts
## 9V block or similar
advantages
- easily replacable
- cheap
- no charging circuit required

disadvantages
- has to be replaced some time
- rated with 50mA or so: https://data.energizer.com/pdfs/522.pdf

## Capacitor Bank
let's assume the following
- Motor needs 200mA in average to perform undocking and moving away: Imotor = 200mA
-  t takes 2s: tdock = 2s
- the motor needs minimally 6V to move: Vmotor,min = 6V
- we can realistically source 2200µF capacitors for 1,50€ (like https://www.digikey.de/de/products/detail/chinsan-elite/UGS1C222MNN1020U/16497196)
- we neglect the energy necessary to switch off the relays and power [[BaSe HW rev4 Microcontroller]]

$$E_{motor} = I_{motor} \cdot t_{dock} \cdot \frac{V_{motor,min} + V_{motor,max}}2 = 0.2A \cdot 2s \cdot \frac{12-6}{2}V = 1.2Ws$$
The necessary capacitance is

$$ C = \frac{2E_{motor}}{U^2} = \frac{2 \cdot 1.2Ws}{(12V)^2} = 16,6mF$$
this would result in 8 of these 2200µF capacitors and 12€. They have a diameter of 10mm and would therefore occupy about 30x30mm pcb area