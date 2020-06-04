For the following examples:

```
// READ MODES
#define ACK 1 // Acknowledge
#define NAK 0 // No Acknowledge

// READ, WRITE
#define WRITE 0 // Write mode
#define READ 1 // Read mode
```

# Init

```
// *** INIT ***  
TRISE = 0x00; // 1 = input, 0 = output
ANSELE = 0x00; // 0 = digital, 1 = analog
  
TRISB = 0xFF; // 1 = input, 0 = output
ANSELB = 0x00; // 0 = digital, 1 = analog
   
TRISD = 0x00; // 1 = input, 0 = output
ANSELD = 0x00; // 0 = digital, 1 = analog
    
PORTD = 0x00; // Port D off

I2C_Master_Init(100000); // i2c init (100kHz, you can also choose another value)
DP_init(); // Display init

/* endlessloop */
while(1)
{   […]   }
```
# Read

### manual

```
/* endlessloop */
while (1)
{
   	DP_setCursor(0, 0); // jump to start
        
        I2C_Master_Start(); // start protocol
        I2C_Master_Write(ADDRESS_TEMP + READ); // read = 1 -> address + 1 // address
        unsigned char temp = I2C_Master_Read(NAK); // read & write in temp
        I2C_Master_Stop(); // end protocol
        
        printf("%i °C", temp); // output value
}
```

### semi-automatic

```
/* endlessloop */
while (1)
{
   	while (1)
{
   	 DP_setCursor(0, 0); // jump to start
        
        I2C_Master_CallSlavePlus(ADDRESS_TEMP, READ); // start + address
        unsigned char temp = I2C_Master_ReadPlus(NAK); // read, store in 'temp' and stop protocol
        
        printf("%i °C", temp); // output value
}

```

### automatic

```
/* endlessloop */
while (1)
{
   	DP_setCursor(0, 0); // jump to start
        
        char temperatur[] = {ACK, NAK}; // 2 bytes, ACK bit first, NAK bit then
        
        I2C_Master_ReadComplete(ADDRESS_TEMP, &temperatur, 2); // start, address, read, stop
        
        printf("%i.%i ", temperatur[MSB], (temperatur[LSB] >> 6) * 25); // lsb: only bits 5, 6, 7 
}
```

# Write

### manual

```
/* endlessloop */
while (1)
{
   	DP_setCursor(0, 0); // zu Startpunkt springen
        
        I2C_Master_Start(); // start protocol
        I2C_Master_Write(ADDRESS_TEMP + WRITE); // read = 1 -> address + 1 // address
        I2C_Master_Write(0xA5); // write 0xA5
        I2C_Master_Stop(); // stop protocol
        
        printf("done!"); // inform user
}
```

### semi-automatic

```
/* endlessloop */
while (1)
{
   	DP_setCursor(0, 0); // jump to start
        
        I2C_Master_CallSlavePlus(ADDRESS_TEMP, WRITE); // start + address
        I2C_Master_WritePlus(0xA5); // write 0xA5
        
        printf("done!”); // inform user
}
```

### automatic

```
/* endlessloop */
while (1)
{
   	DP_setCursor(0, 0); // jump to start
        
        I2C_Master_WriteComplete(ADDRESS_TEMP, (char[]){0xA5, 0x2B}, 2); // start, address, write, stop
        
        printf("done!"); // inform user
}
```