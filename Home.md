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
// *** INITIALISIERUNG ***  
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
