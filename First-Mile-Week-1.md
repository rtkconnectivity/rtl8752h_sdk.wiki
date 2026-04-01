# First Mile Week 1

Hi everyone, I'm David Sun, an engineer who works at Realtek. Today I'm here to introduce to you the chip we'll be showing off for the next few weeks, what we call the RTL8752H.

## What we're doing

For the next few weeks, we'll be showcasing different functionalities of the RTL8752H, going into detail of how the code works, and then even showcasing demo projects that you can do for yourself.

## Why the RTL8752H?

You might be wondering why we're picking the RTL8752H. After all, we have plenty of chipsets that we could've picked from. However, the answer is quite simple, we plan on showcasing simple home projects, and the chipset is a good fit for it.

## The RTL8752H offers these advantages for IoT developers

- It supports multiple protocols including Bluetooth 5.3, 2.4GHz band, and IEEE 802.15.4 communication required for Thread/Zigbee
- Offers ultra-low power consumption, with a deep sleep mode, which significantly extends battery life
- It has flexible GPIO pins and supports several peripheral interfaces, like SPI, I2C, UART and ADC.
- The chip supports a variety of encryption and decryption engines (AES, SHA-256, and TRNG) which are important for IoT devices handling sensitive data.

Leveraging all these technical points allows us to make interesting IoT devices, such as endpoints that can periodically read from a peripheral.

In addition, it has a robust SDK, an SDK that's going to be on GitHub now. Feel free to either try out the stuff we provide, or experiment and see what you come up with.

## Designing Apps for the RTL8752H

In the upcoming weeks, we'll be talking about how you can do your own project, so it's important to be familiar with how the overall software stack works. Here we have a diagram describing the different layers.

The bottom layer is the hardware modules, like the Real-M300V, any peripheral, the Bluetooth Baseband, RF. These will interface with our drivers on the middle layer that we've already implemented. On top is the application layer, which is what you'll be working on. Here you can interface with the middle layer through specific endpoints setup. We'll go over how to specifically use different features, but the basic idea is really that simple. After all, our goal is to make this as easy as possible for you.

## Getting the RTL8752H

Next about the physical board itself. You can get one on Amazon now. Currently it ships directly from the supplier, so it has to travel overseas, so you'll have to give it a week. Don't worry because it'll be worth the wait.

<https://www.amazon.com/dp/B0FHHGRJKP>

## Closing Thoughts

We know that without direction, it can be pretty confusing to know where to start with our chips. Hopefully what I can teach you about our chips in the next few weeks can help bring some clarity on how to make your own projects.