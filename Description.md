# General
In order to use all other functions, you'll need to initialize I2C.
You can do this with the function
```
/**
 * @brief               Initialize I2C as Master
 * @param clockspeed    clockspeed
 */
void I2C_Master_Init(const unsigned long clockspeed);

```
# Coordination
Before you can communicate with a slave, you'll need to start the protocol with the following function first.
```
/**
 * @brief           start I2C communication
 */
void I2C_Master_Start();
```
Next, you'll need to call it.
To do this, you can either stack with the basic functions, or use the extended function

basic:
```
/**
 * @brief           writes content to I2C (i.e. address)
 * @param content   what to write (1st Time: address, 2nd Time: )
 */
void I2C_Master_Write(unsigned);
```

extended (recommended):
```
/** 
 * @brief           calls the slave, must be executed before write or read functions
 * @param address   address of slave
 * @param rw        1 = read, 0 = write
 */
void I2C_Master_CallSlave(unsigned char address, char rw);
```

if we combine the start function with the call function, we get this function:

```
/**
 * @brief           starts the conversion & calls the slave, must be executed before write or read functions
 * @param address   address of slave
 * @param rw        1 = read, 0 = write
 */
void I2C_Master_CallSlavePlus(unsigned char, char);
```

# Transfer

After starting the protocol and calling the slave, we can now write or read content from / to the slave.

To read, we can use this basic function:
```
/**
 * @brief               reads from I2C
 * @param acknowledge   1 means not acknowledge and 0 means acknowledge. This value will be transmitted when we set the ACKEN bit (above). This bit has application only in master receive mode.
 * @return              returns the result that was read
 */
signed short I2C_Master_Read(unsigned short);
```
Inform yourself about when you have to send the ACK bit, and when the NAK bit.

To write, we can use this basic function:
```
/**
 * @brief           writes content to I2C
 * @param content   what to write (1st Time: address, 2nd Time: )
 */
void I2C_Master_Write(unsigned);
```

# General (continue...)

after reading / writing, we have to stop the protocol with the following function