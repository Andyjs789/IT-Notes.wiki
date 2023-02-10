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
