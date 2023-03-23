#  Computer Hardware  

**CPU**  
  - Brain of the computer, does all the calculations and data processing.  

**RAM** (Random Access Memory)  
  - Computers *short term* memory; storing data temporarily.  
    - EX: A chat or text in a word processor  

**Hard drive**  
  - Long-term memory. Holds music, pictures, applications, etc..  

**Motherboard**  
  - The foundation of the computer, allows all components to connect and communicate with each other  

**Power Supply**  
  - Converts electricity onto a format that our computer can use.  

**Programs**  
  - Basic instructions that tell the computer what to do. 
    - Typically store programs on media like hard drives.  

**External Data Bus (EDB)** 
  - A row of wires that interconnect the parts of our computer.  

**Registers**  
  - They let us store the data that our CPU works with. 
    - EX: 1+2=3   *1=register* A     *2=register* B       *3=register* C  

**Memory Controller Chip (MCC)**  
  - A bridge between the CPU and the RAM. Helps to receive the data. 
    - CPU --> MCC --> RAM --> EDB  

**Address bus**  
  - Connects CPU to the MCC. 
    - Sends the *Location* of the data but not the data itself. 
      - MCC goes to the location to receive the data to then send to the EDB.  

**Cache**  
  - Frequently/recently used data that is accessed quickly. Faster than RAM.  
    - **3 levels** (L1,L2,L3)  L1 being the lowest but the fastest.  
      - L3: The largest and slowest of the CPU cache.  
        - Twice as fast as RAM  
          - It's the first CPU cache location to store data after it is transferred from RAM.  
            - L3 cache is often shared by all of the cores in a single CPU.  
      - L2: holds less data than L3, but it has faster access speeds. L2 holds a copy of the most recently accessed data that is not currently in use by the CPU. Each CPU core normally has its own L2 Cache.  
      - L1: holds the data currently in use by the CPU. Each CPU core usually has its own L1 cache  

  - The first time data is accessed, both the initial request for the data and the reply containing the data pass through multiple points.  
    - I/O devices, motherboard busses, RAM, Cables, hard drives, networks, internet, etc..  
    - If the computer needed to go through all these points constantly, it would take too long. Cache speeds up the process by holding a local copy of the most recently accessed data in temporary storage.  
  - **CPU Cache**  
    - CPUs use a system of cache storage to help them quickly access data.  
    - Older computers might store CPU cache in a transistor chip/motherboard.  

**Clock Wire**  
  - When receiving or sending data, it sends voltage to that clock wire to let the CPU know when it can start its calculations.  
    - Sending voltage to clock wire is referred to as a clock cycle.  
      - EX: Computer labelled with 3.4ghz.  
        - Refers to the Clock Speed of the CPU, which is the number of clock cycles that it can hand in a certain time period. 3.4 gigahertz is 3.4 billion cycles per second. That is the MAXIMUM it can go.  

  - Overclocking  
    - Sets the CPU to run at a higher CPU clock frequency rate than the manufacturer's original specifications. 
    - Overclocking involves 3 variables. 
      - The base CPU clock frequency (often measured in GHz)  
      - The core frequency, which is calculated by multiplying the base frequency by the CPU core multipliers. 
      - The core voltage, which needs to be increased in small increments to meet the increasing power demand of the CPU during the overclocking process.  
    - *Warnings of overclocking*  
      - Overheating the CPU/surrounding hardware  
      - Shortens the overall lifespan of the CPU and can void the warranty.  
    - *How to Overclock*  
      - Check if overclocking is supported.
        - Make sure that the CPU is a model that is unlocked for overclocking. 
        - Check the CPU manufacturer's documentation and the computer's motherboard model to see if it supported.  
      - Clean the inside of the computer
        - Check for dust as it helps the overheating process develop faster.  
      - Ensure an appropriate CPU cooler is installed **(CRITICAL)**   
        - Replace the stock CPU cooler with an advanced cooling system as the stock will be most likely be insufficient for cooling an overclocked CPU.  
      - Follow the manufacturer's instructions for overclocking the CPU  
        - Use benchmarking software to establish a baseline for the normal performance of the computer.  
        - Set each CPU core multiplier to the value of the lowest multiplier using either the manufacturer’s overclocking software (recommended) or the BIOS. Then reboot the computer.  
        - Increase each CPU core multiplier by 1 to increase the CPU frequency.   
        - Test each increase for stability using the testing utility provided by the manufacturer.  
          - Fix any problems flagged by the testing tools, especially temperature alerts. If the system becomes too unstable, roll back to the last frequency that produced a stable performance and stop overclocking the CPU.  
          - If the voltage appears to become insufficient to support the new frequency, increase the voltage by 0.05V. Do not increase the voltage above 1.4V without specialized cooling hardware.  
          - If the computer freezes or crashes, it has either become completely unstable or the CPU is not getting enough voltage to support the overclocked frequency. Use the BIOS to return to the last stable frequency or increase the voltage in 0.01V increments until stable.  
        - If stable, reboot the computer before attempting the next increase.  

# CPU  
**CPU Sockets**  
  - Land Grid Array (LGA) and Pin Grid Array (PGA)  
    - LGA  
      - Pins that stick out of the motherboard  
    - PGA  
      - The pins are located on the processor itself  
    - Make sure your CPU and Motherboard is compatible  

**32 and 64 bit**  
  - Specifying how much data it can efficiently handle. 
    - Having a 64 bit operating system are most apparent when you have a large amount of RAM (4G or more). 
      - 64 can handle large amounts of memory more efficiently, being able to run several programs at the same time and switching between them frequently. 
  - To upgrade from 32 bit to 64 bit, you must reformat your hard drive.  

# RAM  
  - We use RAM to store data that we want to access quickly. All RAM are volatile, so when we power off our machines, the data stored in RAM is cleared. 
    - Different Ex of RAM usage:  
      - Typing Documents
      - Video games
        - Not saving, and when the power shuts off, all the data is lost that wasn't saved. RAM is gone once the power is gone. 
  
**Types of RAM**  
  - Dynamic random-access memory (DRAM)
    - Where a one or zero is sent to DRAM, it stores each bit in a microscopic capacitor. 
      - These semiconductors are put into chips that are on the RAM and store our data. 
    - Different types of memory sticks that DRAM chips can be put on
      - Dual Inline Memory Module (DIMM)
  - After DRAM was created, RAM manufacturers built Synchronous DRAM (SDRAM)
    - Type of RAM that is synchronized to our systems' clock speed allowing quicker processing of data. 
    - Today's system, we use Double Data rate SDRAM (DDR SDRAM). Normally referred to as DDR
      - DDR1, DDR2, DDR3, and DDR4 (fastest)
        - DDR is faster, takes up less power and has a larger capacity than SDRAM versions. 

# Motherboard   
  - Allows us to expand our computer's functionality by adding expansion cards, routes power from the power supply and it allows all parts of the computer to communicate with each other.  
  - **Chipset**  
    - Decides how components communicate to each other. 
    - Allows us to manage data between our CPU, RAM, and peripherals. 
    - Made up of two chips
      - Northbridge 
        - Interconnects stuff like RAM and video cards.
      - Southbridge
        - Maintains our Input/Output controllers
          - EX: Hard drives and USB devices.  

 **Expansion slots**  
  - Gives us the ability to increase the functionality of the computer.  
    -  Ex: If you wanted to upgrade your graphics card, you could purchase one and just install it on your motherboard through the expansion slot.  
  - Peripheral Component Interconnect Express (PCIe)   
    - PCIe bus looks like a slot on the motherboard (Connector port)  
    - PCIe base expansion card looks like a smaller circuit board.  

  **Form Factor**  
The size of form factors determine the amount of stuff we can put in it and the amount of space we'll have.
It plays a factor in what expansion slots you might want to use. Make sure that the motherboard can fit any replacement or upgrade that you want to implement. 
Smaller that can't handle much workload
Larger for a powerhouse workstation that you can add lots of functionality to  
  - Common Form Factor  
    - Advanced Technology eXtended (ATX)  
      - ATX motherboard power adaptor has either 20 or 24 pins.
        - 24 is standard as it provides more power to support additional expansion cards, CPU's, and more. 
      - Comes in different sizes  
        - Desktops: full sized ATX's  
    - Information Technology eXtended (ITX)  
      - Smaller than ATX boards  
        - EX: the Intel NUC uses a variation of the ITX boards that comes in three board sizes
          - mini-ITX, nano-ITX, and pico-ITX  

# Hard Drives  
  - Smallest data storage is a bit  
    - It can store one binary digit, so a one OR a zero.  
  - Next largest unit is a byte  
    - Comprised up to 8 bits.  
    - Can hold a letter, number or symbol.  
  - Next largest is a kibibyte (kilobyte (KB))  
    - Made up of 1,024 bytes.  
  - **2 Types of Hard Drives (HDD)**  
    - Uses a spinning platter and a mechanical arm to read and write information   
      - That speed allows you to read and write data faster known as RPM.  
        - Quite fragile due to multiple moving parts.  
    - Solid state drive (SSD)  
      - No moving parts.  
      - Smaller for factor.
      - Utilize non-volatile memory.
  - Interfaces that hard drives use to connect to our system.  
    - ATA uses one cable for data transfer  
    - SATA move data faster and use a more efficient cable.  
    - NVM Express (NVMe)  
      - The drive is added as an expansion slot; allows for greater throughput of data and increased efficiency.  
  - Data Storage Measurements   
    - Decimal  
      - Kilo(3), Mega(6), Giga(9), Tera(12)  
    - Binary  
      - KiB (2^10), MiB (2^20), GiB (2^30), TiB (2^40)  
    - Binary nomenclature are more accurate and more often used in computer engineering for numerical accuracy. 
    - Decimal nomenclature are more commonly used to market computers and computer parts to the general public.  

# Power Supply  
Our computers use DC voltage, so we have to have a way to convert the AC voltage from our power outlet to something we can use. That's what the **Power Supply** does. It converts AC we get from the wall into low voltage DC power that we can use and transmit throughout our computer.  
  - **Direct Current** (DC)  
    - Moves in one direction  
  - **Alternating Current** (AC)  
    - Changes direction constantly  
  - **Amps** (Pulls electricity)
    - The measurement of the amount of electricity coming out of the source.  
    - Pulls as much electricity needed  
  - **Voltage** (Pushes electricity)  
    - 3.3V 
      - DIMMs, chipsets, and some PCI/AGP cards
    - 5V
      - SIMMS, disk drive logic, ISA
    - 12V
      - Motors and voltage regulators with high outputs 
  - **Wattage**
    - The amount of volts and amps that a device needs.  
  - **Volts of alternating current** (VAC)  
    - Americas is normally 110 VAC   
    - Most of the world is 220 VAC  

# Mobile Devices  
Usually very integrated and cannot be removed. The CPU, RAM, and storage might be soldered directly to the devices motherboard. 
  - **System on a chip** (SoC)  
    - Has the CPU, RAM, and sometimes even the storage on a single chip.  
    - Uses less power than if those components were separated.  

# Batteries and Charging Systems  
  - **Charge Cycle**  
    - Measurement of the limited lifespan in rechargeable batteries.   
    - One full charge and discharge of the battery  
  - **Inductive Charging** (Wireless or cordless)
    - Uses electromagnetic induction to provide electricity to portable devices. 
    - Transfers energy through inductive coupling. 
      - Inductive Coupled/Magnetically coupled
        - A changing current through the first wire creates a changing magnetic field around it. The changing magnetic field induces an electromotive force (EMF) in the second wire.  

# Peripherals and Ports  
  - Peripherals are anything that you can connect to your computer externally that adds functionality.  
  - USB  
    - Universal serial bus (USB 2.0 are black and USB 3.0 are blue and 3.1 ports are teal)  
    - USB 2.0 transfers speeds of 480 Mb/s  '
      - Actual speed: 35/40 MB/s  
    - USB 3.0 transfers speeds of 5 Gb/s  
      - Actual speed: 300 MB/s  
    - USB 3.1 transfers speeds of 10 Gb/s  
      - Actual speed: 1.2 GB/s  
    - USB4  
      - Uses a thunderbolt 3 protocol and USB-C cables to transfer data at speeds of 40 Gbps and provide power. 
> NOTE: Mb/s (Megabits per second) transfer speed and MB (Megabyte) is data storage.   
  - DVI  
    - Generally just output video  
  - HDMI  
    - Outputs both video and audio  
  - Plain Old Telephone Service (POTS)  
    - Twisted copper pair wires for landline telephones and dial-up internet.  
    - The Register Jack 11 (RJ-11) connector is used for POTS.  
  - Digital Subscriber Line (DSL)  
    - Direct access to high speed networks through a modem. 
    - The RJ-45 connects to a computer to network elements and is mostly used with ethernet cables.  
  - Cable Internet  
    - Uses a cable TV infrastructure and a modem to provide high-speed internet. 
    - An F type connector is commonly used with cable modems  
  - Fiber-optic Cables (Light)   
    - Contains strands of glass fibers inside an insulated casing that send data long-distance and allow for higher-bandwidth communication.  
  - DB89  
    - Used for older peripherals like keyboards, mice, and joysticks.  
  - Molex  
    - Provides power to drives or devices inside the computer. 
    - Hard drives, disc drives, or video cards. 
  - Punch Down Blocks
    - A terminal strip used to connect telephone or data lines. Quick and easy way to connect wiring.  

# BIOS (Basic input output services)  
The BIOS is software that helps initialize the hardware in our computer and gets our operating system up and running. It is stored on the Motherboard in a memory called, The Read-only Memory Chip (ROM chip).
  - **Drivers**  
    - Contains instructions our CPU needs to understand external devices like keyboards, webcams, and printers.  
  - **ROM**  
    -  It is non-volatile, so it won't erase data upon shutting down the computer.  
  - **UEFI** (Unified Extensible Firmware Interface)  
    - Performs the same functions of starting your computer as a traditional BIOS.  
      - Has more modern and better compatibility and support for newer hardware.  
        - Most hardware out there has UEFI built in.  
  - **Power on Self test** (POST)  
    - Computers runs a test (beeps) in the beginning to make sure all the hardware works correctly before the BIOS.  
      - If there is an error, the computer will produce different beeps to notify you as the video driver or other drivers have yet to load in the POST.  
  - CMOS battery  
    - Stores basic data about booting your computer like the date, time and how you wanted to start up.  

# Putting it all together  
Always make sure that your hardware fits your case but more importantly the **motherboard** you are using. 
  - Installing the processor  
    - Electrostatic discharge  
      - Sending unwanted static into your hardware which could spark/pop your hardware.  
  - **Steps in Order**   
    - Motherboard that fits into your case.  
      - Standoffs  
        - Used to raise and attach your motherboard to the case.  
    - CPU  
      - Make sure the *marker* aligns with the motherboard sockets marker.  
      - Use a little bit of force to secure it in (latch).  
      - Add the thermal paste for your heatsink to your CPU which is connected to a fan that cools it down.  
    - RAM  
      - Locate DIMM slots on your motherboard.  
      - Make sure to hear the click to make sure it's secure in it's slot.  
    - Hard drive  
      - Use one SATA to connect the SSD SATA hard drive onto the motherboard.  
    - Case Fan  
      - There is a small 'X'  
        - Find the label on your motherboard that says rear fans  
          > NOTE: Not all motherboards will have this  
    - Power Supply  
      - Secure your power supply with screws and keeping the cords out of the side/bottom assures no damage to the motherboard or other hardware.  
      - Largest cord powers the motherboard   
      - Mainly connect to the sockets that have the same amount of pins or that match the cords.  
    - Graphics Card  
      -  Into the PCI-Express slot on the motherboard  
        - Place pressure until you hear the click  
    - Peripherals  
        - Monitor, Mouse, Speakers, Printers, etc...  

# Mobile Display Types  
  - **Liquid Crystal Display** (LCD)  
    - Crystals that can be manipulated with electricity  
    - Requires backlighting, often provided by LEDs  
    - Displays that need backlighting are also called non-emissive or passive displays  
    - Polarizers on either side of the liquid crystal layer control the path of the backlight to ensure the light is aimed towards the user. 
    - **Common LCD Displays**  
      - In-Plane Switching (IPS)  
        - Liquid crystals are aligned horizontally to the screen.  
        - Positives: Vibrant colors, high quality graphics, wide viewing areas.  
        - Negatives: Expensive, lower refresh rates and slow response times. 
          - IPS Glow: Where the backlight is visible from the side viewing angles.  
      - **Twisted Nematic** (TN)  
How it works: In TN displays, the liquid crystals are twisted. When voltage is applied, the crystals will untwist to change the angle of the light they transmit.  
        - Uses:  TN displays are appropriate for basic business use (e.g., email, document, and spreadsheet applications). They are also used for games that need rapid display response times.  
        - Positives: TN displays are low cost, easy to produce, have excellent refresh rates, response times, and resolutions. They are versatile and can be manufactured for any size and/or shape.  
        - Negatives: TN displays have narrow viewing angles, low image quality, color distortion, and poor color accuracy and contrast.  
      - **VA-Vertical Alignment**   
How it works: In VA displays, the liquid crystal molecules are vertically aligned. They tilt when electricity passes through them.  
        - Uses: VA displays are intended for general purpose. Provides mid-range performance for graphic work, movies, and TV.  
        - Positives: VA displays offer great contrast, deep black shades, and fast response times. They are mid-range quality for refresh rates, image quality, viewing angle, and color reproduction.   
        - Negatives: On VA displays, motion blur and ghosting occurs with fast-motion visuals.  
      - **Organic Light Emitting Diodes** (OLED)
OLEDs are diodes that emit light using organic (carbon-based) materials when electricity is passed through the diodes. Displays that are able to convert electricity into light are called emissive or active displays.  
        - How it works: The basic structure of an OLED display consists of an emissive layer placed between a cathode (which injects electrons) and an anode (which removes electrons). Electricity enters through the cathode layer, passes into the emissive layer and conductive layer to create light, then out through the anode layer.  
        - Uses:  OLED display technology can be used in foldable smartphones, rollable TVs, as backlighting in LCD TVs, for gaming, and inside VR headsets.  
        - Positives: OLED displays deliver excellent picture quality, wide viewing angles, infinite contrast, fast response rate, and brilliant colors with true blacks. They are energy efficient, simpler to make, and much thinner than LCDs. OLED panels can be built to be flexible and even rollable.  
        - Negatives: OLED displays are sensitive to light and moisture. Blue LEDs degrade faster than other LED colors causing color distortion over time. They are also prone to image retention and burn-in.  
      - **Active Matrix Organic Light Emitting Diode** (AMOLED)
Active Matrix Organic Light Emitting Diode (AMOLED) and Super AMOLED are recent technologies used in smartphone displays.   
        - How it works: AMOLED displays are a type of OLED panel that uses active matrix technology. Active-matrix displays have active capacitors arranged in a matrix with thin film transistors (TFTs). This technology enables the control of each individual pixel for rapid state changes, including changing brightness and color. AMOLEDs have touchscreen functions integrated into the screen.  
        - Uses: AMOLED and Super AMOLED panels are used in high-end mobile devices, flat screen monitors, curved screens, and touchscreens.  
        - Positives: AMOLED displays offer a high picture quality and fast response time. Color and brightness are consistent across the screen. Fast-moving images and motion are displayed clearly without blurring or ghosting. Super AMOLED panels can display a wider range of colors with enhanced contrast, which makes them easy to view in a wider variety of lighting conditions.  
        - Negatives: AMOLED displays have the same problems as OLED displays (listed above) plus AMOLED panels can be difficult and expensive to manufacture.  
      - **Inorganic mini-LEDs** (mLEDs)  
Inorganic mini-LEDs (mLEDs) are a next-generation, emissive display technology. 
        - How it works: Mini-LED displays work the same way that OLED displays work, but the individual LED size is much smaller at approximately 50-60 micrometers.  
        - Uses: Mini-LED displays are used for LCD backlighting in smartphones, public information displays, signage, electronics, vehicle displays, and more. Mini-LEDs are also the tech behind “Liquid Retina XDR” screens.  
        - Positives: Mini-LED displays offer ultra high luminance, superior HDR fineness, long lifetimes, thin panels, and are readable in sunlight. They are also less expensive than micro-LED displays.  
        - Negatives: Mini-LED displays, when used as LCD backlighting, are limited by the properties of LCD technology. Mini-LED displays for mobile devices are more expensive than OLED displays.   
      - **Inorganic micro-LEDs** (μLEDs)
Micro-LEDs (μLEDs) are also emissive, next-generation displays. 
        - How it works: Micro-LED displays work the same way that OLED displays work, but the individual LED size is extremely small at 15 micrometers.  
        - Uses: Micro-LED displays can be used in smartphones, AR/VR headsets, wearables, public information displays, wall-sized TVs, vehicle displays, and more.  
        - Positives: Micro-LED displays offer superior performances across virtually all common display features, such as brightness, reaction speeds, power consumption, durability, color gamut, stability, viewing angles, HDR, contrast, refresh rates, transparency, seamless connectivity, and more. Micro-LED displays are readable in sunlight and have sensor integration capability.  
        - Negatives: Micro-LED displays are expensive to manufacture and are not yet ready for mass production. 
> Key Takeaways  
  - Common LCDs include:  
    - IPS, TN, and VA-Vertical Alignment displays  
  - Common OLED    
    - AMOLED, mLEDs, and uLEDs  

