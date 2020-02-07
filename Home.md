Welcome to the i2c wiki!

# Usage 

For the following examples:

```
// READ MODES
#define ACK 1 // Acknowledge
#define NAK 0 // No Acknowledge

// READ, WRITE
#define WRITE 0 // Write mode
#define READ 1 // Read mode
```

## Init

```
// *** INIT ***  
TRISE = 0x00; // Port B als Input definieren
ANSELE = 0x00; // Port B auf digital setzen
  
TRISB = 0xFF; // input
ANSELB = 0x00; // digital
   
TRISD = 0x00; // output
ANSELD = 0x00; // digital
    
PORTD = 0x00; // Port D off

I2C_Master_Init(); // i2c init
DP_init(); // Display init

/* endlessloop */
while(1)
{   […]   }
```
## Read

### manual

```
/* endlessloop */
while (1)
{
   	DP_setCursor(0, 0); // jump to start
        
        I2C_Master_Start(); // start protocoll
        I2C_Master_Write(ADDRESS_TEMP + READ); // read = 1 -> address + 1 // address
        unsigned char temp = I2C_Master_Read(NAK); // read & write in temp
        I2C_Master_Stop(); // end protocoll
        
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
   	 DP_setCursor(0, 0); // zu Startpunkt springen
        
        I2C_Master_CallSlavePlus(ADDRESS_TEMP, READ); // starten + addressieren
        unsigned char temp = I2C_Master_ReadPlus(NAK); // lesen und in temp schreiben + beenden
        
        printf("%i °C", temp); // Messwert ausgeben
}

```

### automatic

```
/* endlessloop */
while (1)
{
   	DP_setCursor(0, 0); // jump to start
        
        I2C_Master_Start(); // start protocoll
        I2C_Master_Write(ADDRESS_TEMP + READ); // read = 1 -> address + 1 // address
        unsigned char temp = I2C_Master_Read(NAK); // read & write in temp
        I2C_Master_Stop(); // end protocoll
        
        printf("%i °C", temp); // output value
}
```