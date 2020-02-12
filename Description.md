# General
To use all other functions, you must first initialize I2C.
You can do this with the function
```
/**
 * @brief               Initialize I2C as Master
 * @param clockspeed    clockspeed
 */
void I2C_Master_Init(const unsigned long clockspeed);

```
# Coordination
Before you can communicate with a slave, you must first start the protocol with the following function:
```
/**
 * @brief           start I2C communication
 */
void I2C_Master_Start();
```
Next you must call the slave.
You can either stay with the basic functions or use the advanced function

basic:
```
/**
 * @brief           writes content to I2C (i.e. address)
 * @param content   what to write (1st Time: address, 2nd Time: )
 */
void I2C_Master_Write(unsigned);
```

advanced (recommended):
```
/** 
 * @brief           calls the slave, must be executed before write or read functions
 * @param address   address of slave
 * @param rw        1 = read, 0 = write
 */
void I2C_Master_CallSlave(unsigned char address, char rw);
```

If we now combine the start function with the call function, we get this function:

```
/**
 * @brief           starts the conversion & calls the slave, must be executed before write or read functions
 * @param address   address of slave
 * @param rw        1 = read, 0 = write
 */
void I2C_Master_CallSlavePlus(unsigned char, char);
```

# Transfer

After starting the protocol and calling the slave we can now write or read contents from/to the slave.

For reading we can use this basic function:
```
/**
 * @brief               reads from I2C
 * @param acknowledge   1 means acknowledge and 0 means not acknowledge. This value will be transmitted when we set the ACKEN bit (above). This bit has application only in master receive mode.
 * @return              returns the result that was read
 */
signed short I2C_Master_Read(unsigned short);
```
Find out when to send the ACK bit and when to send the NAK bit.

For writing we can use this basic function:
```
/**
 * @brief           writes content to I2C
 * @param content   what to write (1st Time: address, 2nd Time: )
 */
void I2C_Master_Write(unsigned);
```

# General (continued...)

After reading / writing we have to stop the protocol with the following function
```
/**
 * @brief           Stop
 */
void I2C_Master_Stop();
```

We could also use the restart function to combine the stop and start functions:

```
/**
 * @brief           restart -> if start() without having stopped before
 */
void I2C_Master_Restart();
```

# Transfer (continued...)

To simplify the use of this library, I have decided to add the following functions to combine the read/write function with the stop function

Read:
```
/**
 * @brief               reads from I2C & stops the conversion
 * @param acknowledge   1 means acknowledge and 0 means not acknowledge. This value will be transmitted when we set the ACKEN bit (above). This bit has application only in master receive mode.
 * @return              returns the result that was read
 */
signed short I2C_Master_ReadPlus(unsigned short);
```

Write:
```
/**
 * @brief           writes content to I2C & stops the conversion
 * @param content   what to write (1st Time: address, 2nd Time: )
 */
void I2C_Master_WritePlus(unsigned);
```

We can use these functions as the last transfer function.

***

So far we can execute a protocol with only two commands (CallSlavePlus, ReadPlus/WritePlus)

But wouldn't it be easier to have just one function for the entire protocol?

For this reason I have created the following functions, combining the functions CallSlavePlus and ReadPlus/WritePlus with a flexible number of bytes to send or read

Read:
```
/**
 * @brief                   starts the conversion, calls a slave, performs multiple write actions and stops the conversion
 * @param address           address of slave
 * @param byte              pointer to ACK / NAK Bits: READ RESULTS WILL BE STORED IN THIS ARRAY!!!!
 * @param contentlength     length of the array "byte": 1 per index, if content is a single char, write "1"
 */
void I2C_Master_ReadComplete(unsigned char, unsigned char *, unsigned char);
```
the parameter "byte" initially contains the ACK / NAK bits, but is then overwritten in the function with the corresponding read results

Write:
```
/**
 * @brief                   starts the conversion, calls a slave, performs multiple write actions and stops the conversion
 * @param address           address of slave
 * @param content           char or char array, consisting of all arguments that have to be written
 * @param contentlength     length of the array "content": 1 per index, if content is a single char, write "1"
 */
void I2C_Master_WriteComplete(unsigned char, unsigned char*, char);
```

# Conclusion

You can either

1. initialize
2. start
3. Addressing
4. write / read
5. stop

the protocol, 

1. initialize
2. start & address
4. write / read & stop

the protocol or simply

1. initialize
2. start, address, write / read & stop

the protocol

for examples, visit the page [Examples](https://github.com/dxstiny/i2c/wiki/Examples)