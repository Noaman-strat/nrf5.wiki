
## 1. Disable NRF_LOG
```
// <e> NRF_LOG_ENABLED - nrf_log - Logger
//==========================================================
#ifndef NRF_LOG_ENABLED
#define NRF_LOG_ENABLED 0
```

## 2. Adjust the idle_state_handle(void) function
```
static void idle_state_handle(void)
{

    nrf_pwr_mgmt_run();
    /* comment out this section
    for some reason, the NRF_LOG_PROCESS is not returning false
    if (NRF_LOG_PROCESS() == false)
    {
        nrf_pwr_mgmt_run();
    }
    */
}
```

## 3. Comment out NRF LOG related statements:
```
int main(void)
{
    // Initialize.
   // log_init();
    timers_init();
   // leds_init();
    power_management_init();
    ble_stack_init();
    advertising_init();

    // Start execution.
//    NRF_LOG_INFO("Beacon example started.");
    advertising_start();

    // Enter main loop.
    for (;; )
    {
        idle_state_handle();
    }
}
```
