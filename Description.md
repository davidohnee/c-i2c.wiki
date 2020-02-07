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

# General (continued...)

after reading / writing, we have to stop the protocol with the following function
```
/**
 * @brief           Stop
 */
void I2C_Master_Stop();
```

We could also use the restart function, to combine a stop and start function:

```
/**
 * @brief           restart -> if start() without having stopped before
 */
void I2C_Master_Restart();
```

# Transfer (continued...)

To simplify the usage of this library, I decided to add the following functions, to combine the read/write function with the stop function

Read:
```
/**
 * @brief               reads from I2C & stops the conversion
 * @param acknowledge   1 means not acknowledge and 0 means acknowledge. This value will be transmitted when we set the ACKEN bit (above). This bit has application only in master receive mode.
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

We can use these functions as the final transfer function.

Until now, we can execute a protocol with just two commands (CallSlavePlus, ReadPlus/WritePlus)

Wouldn't it be easier to have only one function for the whole protocol?
Yes.

For this reason, I created the following functions, combining the functions CallSlavePlus and ReadPlus/WritePlus with a flexible amount of bytes to send or read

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
the parameter "byte" contains the ACK / NAK bits at first, but will then be overwritten in the function with the corresponding results read.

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

You can either:

1. initialize
2. start
3. address
4. write / read
5. stop

the protocol,

1. initialize
2. start & address
4. write / read & stop

the protocol or just

1. initialize
2. start, address, write / read & stop

the protocol.

for examples, visit the page '(Examples)[https://github.com/dxstiny/i2c/wiki/Examples]'