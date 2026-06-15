# Peregrine2 motion controller

## Install required packages
```
python -mpip install pyserial alshain
```

## Quick start
```python
import alshain
import serial
import sys

# Serial port as first command line parameter
com = serial.Serial( sys.argv[1], alshain.BAUDRATE, timeout = 0.25 )

dev = alshain.Peregrine2( com, address = 1 )
```

## Parameters
```python
dev.read( alshain.Peregrine2.Parameters.ENCODER_A )
dev.read( alshain.Peregrine2.Parameters.ENCODER_B )
dev.read( alshain.Peregrine2.Parameters.POSITION_A )
dev.read( alshain.Peregrine2.Parameters.POSITION_B )

dev.read( alshain.Peregrine2.Parameters.TARGET_A )
dev.read( alshain.Peregrine2.Parameters.TARGET_B )

dev.read( alshain.Peregrine2.Parameters.STEPRATE_A )
dev.read( alshain.Peregrine2.Parameters.STEPRATE_B )

dev.read( alshain.Peregrine2.Parameters.ENABLED_A )
dev.read( alshain.Peregrine2.Parameters.ENABLED_B )


dev.read( alshain.Peregrine2.Parameters.PATH_A_T )
dev.read( alshain.Peregrine2.Parameters.PATH_A_T0 )
dev.read( alshain.Peregrine2.Parameters.PATH_A_T1 )
dev.read( alshain.Peregrine2.Parameters.PATH_A_T2 )

dev.read( alshain.Peregrine2.Parameters.PATH_B_T )
dev.read( alshain.Peregrine2.Parameters.PATH_B_T0 )
dev.read( alshain.Peregrine2.Parameters.PATH_B_T1 )
dev.read( alshain.Peregrine2.Parameters.PATH_B_T2 )

dev.read( alshain.Peregrine2.Parameters.PATH_A_X0 )
dev.read( alshain.Peregrine2.Parameters.PATH_A_X1 )
dev.read( alshain.Peregrine2.Parameters.PATH_B_X0 )
dev.read( alshain.Peregrine2.Parameters.PATH_B_X1 )

dev.read( alshain.Peregrine2.Parameters.LIMIT_A_MINUS )
dev.read( alshain.Peregrine2.Parameters.LIMIT_A_PLUS )
dev.read( alshain.Peregrine2.Parameters.LIMIT_B_MINUS )
dev.read( alshain.Peregrine2.Parameters.LIMIT_B_PLUS )


dev.write( alshain.Peregrine2.Parameters.LIMIT_A_MINUS_MODE )
dev.write( alshain.Peregrine2.Parameters.LIMIT_A_PLUS_MODE )
dev.write( alshain.Peregrine2.Parameters.LIMIT_B_MINUS_MODE )
dev.write( alshain.Peregrine2.Parameters.LIMIT_B_PLUS_MODE )


dev.write( alshain.Peregrine2.Parameters.DRIVE_CFG_A )
dev.write( alshain.Peregrine2.Parameters.DRIVE_CFG_B )

dev.write( alshain.Peregrine2.Parameters.MOTOR_DIR_A )
dev.write( alshain.Peregrine2.Parameters.MOTOR_DIR_B )


dev.read( alshain.Peregrine2.Parameters.ERROR_GAIN_A )
dev.read( alshain.Peregrine2.Parameters.LQR_K0_A )
dev.read( alshain.Peregrine2.Parameters.LQR_K1_A )
dev.read( alshain.Peregrine2.Parameters.DEADZONE_A )
dev.read( alshain.Peregrine2.Parameters.SLEWRATE_A )

dev.read( alshain.Peregrine2.Parameters.ERROR_GAIN_B )
dev.read( alshain.Peregrine2.Parameters.LQR_K0_B )
dev.read( alshain.Peregrine2.Parameters.LQR_K1_B )
dev.read( alshain.Peregrine2.Parameters.DEADZONE_B )
dev.read( alshain.Peregrine2.Parameters.SLEWRATE_B )

dev.read( alshain.Peregrine2.Parameters.EMG_STOP )
# Peregrine sets EMG_STOP_LATCH to 1 when emergency stop activated. User must clear it manually.
# Clears also in power loss
dev.read( alshain.Peregrine2.Parameters.EMG_STOP_LATCH )


dev.read( alshain.Peregrine2.Parameters.IMON0 )
dev.read( alshain.Peregrine2.Parameters.IMON1 )
dev.read( alshain.Peregrine2.Parameters.A0 )
dev.read( alshain.Peregrine2.Parameters.A1 )
dev.read( alshain.Peregrine2.Parameters.A2 )
dev.read( alshain.Peregrine2.Parameters.VMON )

dev.read( alshain.Peregrine2.Parameters.GPIO0 )
dev.read( alshain.Peregrine2.Parameters.GPIO1 )

dev.write( alshain.Peregrine2.Parameters.IDAC1 )
dev.write( alshain.Peregrine2.Parameters.IDAC2 )

dev.write( alshain.Peregrine2.Parameters.MODULE_A )
dev.write( alshain.Peregrine2.Parameters.MODULE_B )


dev.write( alshain.Peregrine2.Parameters.HBRIDGE_PWM_A )
dev.write( alshain.Peregrine2.Parameters.HBRIDGE_PWM_B )

dev.write( alshain.Peregrine2.Parameters.FDIR_MAX_ERROR_A )
dev.read( alshain.Peregrine2.Parameters.FDIR_STATE_A )

dev.write( alshain.Peregrine2.Parameters.FDIR_MAX_ERROR_B )
dev.read( alshain.Peregrine2.Parameters.FDIR_STATE_B )

dev.write( alshain.Peregrine2.Parameters.ANALOG_THRESHOLD_0 )
dev.write( alshain.Peregrine2.Parameters.ANALOG_TH_0_HYST )
dev.read( alshain.Peregrine2.Parameters.ANALOG_TH_0_POS_A )
dev.read( alshain.Peregrine2.Parameters.ANALOG_TH_0_POS_B )
dev.read( alshain.Peregrine2.Parameters.ANALOG_TH_0_STATE )

dev.write( alshain.Peregrine2.Parameters.ANALOG_THRESHOLD_1 )
dev.write( alshain.Peregrine2.Parameters.ANALOG_TH_1_HYST )
dev.read( alshain.Peregrine2.Parameters.ANALOG_TH_1_POS_A )
dev.read( alshain.Peregrine2.Parameters.ANALOG_TH_1_POS_B )
dev.read( alshain.Peregrine2.Parameters.ANALOG_TH_1_STATE )

dev.write( alshain.Peregrine2.Parameters.SERVO_LOOP_ENABLED_A )
dev.write( alshain.Peregrine2.Parameters.SERVO_LOOP_ENABLED_B )
```