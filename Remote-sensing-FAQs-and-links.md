# Measuring light with satellites, how is it done?

## What is a spectrometer?

A spectrometer is a scientific instrument designed to analyze light energy in terms of its various wavelengths. It uses a diffraction grating to split incoming light into its component wavelengths and then measures the intensity of each wavelength using a charge-coupled device (CCD). The resulting data is then converted into digital numbers, which can be used to identify the specific chemical or physical properties of the light source. Spectrometers are used in a variety of fields, including astronomy, chemistry, and materials science, to gain a deeper understanding of the composition and behavior of different materials and substances. See https://imagine.gsfc.nasa.gov/educators/lessons/xray_spectra/background-spectroscopy.html for more information and see also: https://imagine.gsfc.nasa.gov/science/toolbox/spectra1.html


![Image by NASA](https://user-images.githubusercontent.com/44413723/228604758-0f9378e0-7364-451e-a7cc-a3cb3b42f091.png)

Image by NASA


## What is a digital number?

When we use a camera or a scientific instrument to measure light, we get a digital number that tells us how bright or intense the light is. Think of it like a scale that tells us how heavy something is. In the case of cameras, the digital number is represented by a combination of numbers that correspond to the red, green, and blue colors that make up the image. So, when we see the number (255, 255, 255), we know that it represents pure white, and when we see the number (0, 0, 0), we know that it represents pure black.

To make sense of these digital numbers, we need to calibrate the instrument we are using. This involves establishing a relationship between the voltages measured by the instrument, the digital numbers produced, and the actual physical units of energy that the light represents. For example, if we want to measure the amount of light energy that is being emitted by a surface, we might measure it in watts per unit area (such as per square centimeter). By doing this, we can use digital numbers to accurately measure and compare the intensity of different sources of light. See: https://crisp.nus.edu.sg/~research/tutorial/image.htm 

## What do radiance and reflectance mean? 

When we use a scientific instrument to observe an object, we measure the amount of light that is being emitted or reflected by that object. This measurement is called radiance, and it takes into account many factors such as how much light is being emitted by the object, how much is being scattered or absorbed by the atmosphere, and how the object is positioned relative to the observer and the light source.

Another important concept related to light measurement is reflectance. This is the ratio of the amount of light that is leaving the object, compared to the amount of light that is hitting it. As it is a ratio, there are no units. Reflectance is important because it can tell us about the properties of the object itself. For example, a mirror reflects most of the light that hits it, while a black piece of paper reflects very little light. 

https://seadas.gsfc.nasa.gov/help-8.3.0/rad2refl/Rad2ReflAlgorithmSpecification.html#:~:text=Radiance%20is%20the%20variable%20directly,it%2C%20and%20it%20is%20dimensionless.

## What is surface reflectance? 
Surface reflectance refers to the amount of light that is reflected from the surface of the Earth and measured by a sensor on a satellite or aircraft.

When the sun shines down on the Earth's surface, some of the light is absorbed by the surface and some of it is reflected back into space. The amount of light that is reflected depends on many factors, such as the type of surface (e.g. water, vegetation, soil), the angle of the sun's rays, and the properties of the atmosphere through which the light travels.

Scientists use remote sensing instruments to measure the amount of light that is reflected from the Earth's surface, which can provide important information about land cover, vegetation health, and other environmental factors. However, the amount of light that is actually measured by the instrument can be affected by atmospheric conditions, viewing geometry, sensor quality, and more.

To account for these effects, scientists use mathematical algorithms to estimate the surface reflectance. This involves correcting the measured light signal for atmospheric scattering and absorption, and other factors that can impact the measurement. By doing this, scientists can more accurately measure the amount of light that is being reflected from the Earth's surface and use this information to study and monitor changes in the environment. More information can be found here: https://www.usgs.gov/land-resources/nli/landsat/landsat-surface-reflectance?qt-science_support_page_related_con=0#qt-science_support_page_related_con

## The remote sensing process

![image](https://user-images.githubusercontent.com/44413723/228608108-b6fbb39b-766c-4054-9ada-aff03c920ec0.png)

Image from the Canadian Government: https://natural-resources.canada.ca/maps-tools-and-publications/satellite-imagery-and-air-photos/tutorial-fundamentals-remote-sensing/introduction/9363

1. Energy Source or Illumination (A) - the first requirement for remote sensing is to have an energy source which illuminates or provides electromagnetic energy to the target of interest.

2. Radiation and the Atmosphere (B) - as the energy travels from its source to the target, it will come in contact with and interact with the atmosphere it passes through. This interaction may take place a second time as the energy travels from the target to the sensor.

3. Interaction with the Target (C) - once the energy makes its way to the target through the atmosphere, it interacts with the target depending on the properties of both the target and the radiation.

4. Recording of Energy by the Sensor (D) - after the energy has been scattered by, or emitted from the target, we require a sensor (remote - not in contact with the target) to collect and record the electromagnetic radiation.

5. Transmission, Reception, and Processing (E) - the energy recorded by the sensor has to be transmitted, often in electronic form, to a receiving and processing station where the data are processed into an image (hardcopy and/or digital).

6. Interpretation and Analysis (F) - the processed image is interpreted, visually and/or digitally or electronically, to extract information about the target which was illuminated.

7. Application (G) - the final element of the remote sensing process is achieved when we apply the information we have been able to extract from the imagery about the target in order to better understand it, reveal some new information, or assist in solving a particular problem.

