The controller communicates with the puzzle modules using I2C/TWI. The controller assumes the role of the master (joining the I2C bus without a address) and the modules take the roles of slaves with some static address between 8 and 127. Each module that joins the bus must have it's own unique address.

# General Procedure

