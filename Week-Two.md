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

# Mother Board   
  - Allows us to expand our computer's functionality by adding expansion cards, routes power from the power supply and it allows all parts of the computer to communicate with each other. 
  **Chipset**  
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
  - Direct Current (DC)  
    - Moves in one direction  
  - Alternating Current (AC)  
    - Changes direction constantly  
  - Amps (Pulls electricity)
    - The measurement of the amount of electricity coming out of the source.  
    - Pulls as much electricity needed  
  - Voltage (Pushes electricity)  
    - 3.3V 
      - DIMMs, chipsets, and some PCI/AGP cards
    - 5V
      - SIMMS, disk drive logic, ISA
    - 12V
      - Motors and voltage regulators with high outputs 
  - Wattage
    - The amount of volts and amps that a device needs.  
  - Volts of alternating current (VAC)  
    - Americas is normally 110 VAC   
    - Most of the world is 220 VAC  

# Mobile Devices  
Usually very integrated and cannot be removed. The CPU, RAM, and storage might be soldered directly to the devices motherboard. 
  - System on a chip (SoC)  
    - Has the CPU, RAM, and sometimes even the storage on a single chip.  
    - Uses less power than if those components were separated.  

# Batteries and Charging Systems  
  - Charge Cycle  
    - Measurement of the limited lifespan in rechargeable batteries.   
    - One full charge and discharge of the battery  
  - Inductive Charging (Wireless or cordless)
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
  - 