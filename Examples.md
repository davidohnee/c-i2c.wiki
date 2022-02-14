For the following examples:

```c
// READ MODES
#define ACK 1 // Acknowledge
#define NAK 0 // No Acknowledge

// READ, WRITE
#define WRITE 0 // Write mode
#define READ 1 // Read mode
```

# Init

```c
// *** INIT ***  
TRISE = 0x00; // 1 = input, 0 = output
ANSELE = 0x00; // 0 = digital, 1 = analog
  
TRISB = 0xFF; // 1 = input, 0 = output
ANSELB = 0x00; // 0 = digital, 1 = analog
   
TRISD = 0x00; // 1 = input, 0 = output
ANSELD = 0x00; // 0 = digital, 1 = analog
    
PORTD = 0x00; // Port D off

// Only the following line is important for you
I2C_Master_Init(100000); // i2c init (100kHz, you can also choose another value)

/* endlessloop */
while(1)
{   […]   }
```
# Read

### manual

```c
/* endlessloop */
while (1)
{
        I2C_Master_Start(); // start protocol
        I2C_Master_Write(ADDRESS_TEMP + READ); // read = 1 -> address + 1 // address
        unsigned char temp = I2C_Master_Read(NAK); // read & write in temp
        I2C_Master_Stop(); // end protocol
        
        printf("%i °C", temp); // output value
}
```

### semi-automatic

```c
/* endlessloop */
while (1)
{       
        I2C_Master_CallSlavePlus(ADDRESS_TEMP, READ); // start + address
        unsigned char temp = I2C_Master_ReadPlus(NAK); // read, store in 'temp' and stop protocol
        
        printf("%i °C", temp); // output value
}

```

### automatic

```c
/* endlessloop */
while (1)
{       
        char temperature[] = {ACK, NAK}; // 2 bytes, ACK bit first, NAK bit then
        
        I2C_Master_ReadComplete(ADDRESS_TEMP, &temperature, 2); // start, address, read, stop
        
        printf("%i.%i ", temperature[MSB], (temperature[LSB] >> 6) * 25); // lsb: only bits 5, 6, 7 
}
```

# Write

### manual

```c
/* endlessloop */
while (1)
{
        I2C_Master_Start(); // start protocol
        I2C_Master_Write(ADDRESS_TEMP + WRITE); // read = 1 -> address + 1 // address
        I2C_Master_Write(0xA5); // write 0xA5
        I2C_Master_Stop(); // stop protocol
        
        printf("done!"); // inform user
}
```

### semi-automatic

```c
/* endlessloop */
while (1)
{       
        I2C_Master_CallSlavePlus(ADDRESS_TEMP, WRITE); // start + address
        I2C_Master_WritePlus(0xA5); // write 0xA5
        
        printf("done!”); // inform user
}
```

### automatic

```c
/* endlessloop */
while (1)
{       
        I2C_Master_WriteComplete(ADDRESS_TEMP, (char[]){0xA5, 0x2B}, 2); // start, address, write, stop
        
        printf("done!"); // inform user
}
```