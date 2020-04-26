Since Raytac modules do not have a 32KHz crystal, we need to change the clock source to RC for the SDH and ohter functions to work properly.

In file sdk_config.h find and change the following:
1. NRF_SDH_CLOCK_LF_SRC (from 1 to 0)
2. NRF_SDH_CLOCK_LF_RC_CTIV (from 0 to 1)
3. you may also need to change NRFX_CLOCK_CONFIG_LF_SRC and CLOCK_CONFIG_LF_SRC to 0.

Leaving NRFX_CLOCK_CONFIG_LF_SRC and CLOCK_CONFIG_LF_SRC as 1 worked in the basic beacon example because it does not use any peripheral.