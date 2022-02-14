# General
In order to use all functions, I2C must be initialised.
This can be done with the function
```c
/**
 * @brief               Initialise I2C as Master
 * @param clockspeed    clockspeed
 */
void I2C_Master_Init(const unsigned long clockspeed);
```
# Coordination
Before one can communicate with a slave, one must first start the protocol with the following function:
```c
/**
 * @brief           start I2C communication
 */
void I2C_Master_Start();
```
Next, one must call the slave.
You can either stick with the basic function or use the advanced function

basic:
```c
/**
 * @brief           writes content to I2C (i.e. address)
 * @param content   what to write (1st Time: address, 2nd Time: data)
 */
void I2C_Master_Write(unsigned);
```

advanced (recommended):
```c
/** 
 * @brief           calls the slave, must be executed before write or read functions
 * @param address   address of slave
 * @param rw        1 = read, 0 = write
 */
void I2C_Master_CallSlave(unsigned char address, char rw);
```

If we now combine the start function with the call function, we get this function:

```c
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
```c
/**
 * @brief               reads from I2C
 * @param acknowledge   1 means acknowledge and 0 means not acknowledge. This value will be transmitted when we set the ACKEN bit (above). This bit has application only in master receive mode.
 * @return              returns the result that was read
 */
signed short I2C_Master_Read(unsigned short);
```
Find out when to send the ACK bit and when to send the NAK bit.

For writing we can use this basic function:
```c
/**
 * @brief           writes content to I2C
 * @param content   what to write (1st Time: address, 2nd Time: )
 */
void I2C_Master_Write(unsigned);
```

# General (continued...)

After reading / writing we have to stop the protocol with the following function
```c
/**
 * @brief           Stop
 */
void I2C_Master_Stop();
```

We can also use the restart function to combine the stop and start functions:

```c
/**
 * @brief           restart -> if start() without having stopped before
 */
void I2C_Master_Restart();
```

# Transfer (continued...)

To simplify the use of this library, I have decided to add the following functions to combine the read/write function with the stop function

Read:
```c
/**
 * @brief               reads from I2C & stops the conversion
 * @param acknowledge   1 means acknowledge and 0 means not acknowledge. This value will be transmitted when we set the ACKEN bit (above). This bit has application only in master receive mode.
 * @return              returns the result that was read
 */
signed short I2C_Master_ReadPlus(unsigned short);
```

Write:
```c
/**
 * @brief           writes content to I2C & stops the conversion
 * @param content   what to write (1st Time: address, 2nd Time: )
 */
void I2C_Master_WritePlus(unsigned);
```

We can use these functions as the last transfer function.

***

So far we can execute a protocol with only two commands (CallSlavePlus, ReadPlus/WritePlus)

But wouldn't it be easier to just have one function for the entire protocol?

For this reason I have created the following functions, combining the functions CallSlavePlus and ReadPlus/WritePlus with a flexible number of bytes to send or read

Read:
```c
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
```c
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

1. initialise
2. start
3. Addressing
4. write / read
5. stop

the protocol, 

1. initialise
2. start & address
4. write / read & stop

the protocol or simply

1. initialise
2. start, address, write / read & stop

the protocol

for examples, visit the page [Examples](https://github.com/dxstiny/i2c/wiki/Examples)