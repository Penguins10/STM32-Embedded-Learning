# UART_Interrupt_Console

This project made use of the STM32 HAL library to build a single-key command console over UART. It uses interrupts: the CPU keeps the LED blinking until the user presses a specific key to pause it or to continue

## Hardware

- Board : NUCLEO-F446RE
- Pin : PA2 (USART2_TX) and PA3 (USART2_RX) go to the PC through the ST-LINK virtual COM port, PC13 is connected to the user button, PA5 is connected to the onboard green LED
- Serial settings : 115200 baud, 8 data bits, no parity, 1 stop bit

## What it does

First, the menu is printed once at startup with the LED also starting to blink automatically. Afterwards, HAL_UART_Receive_IT stays listening in the background for the next command. The received key then sets a flag with the main loop running the matching command. The LED in turn blinks every 500 ms without waiting for an input. 

| Key | Action |
|-----|--------|
| 1 |Pause/Resume the LED blink |
| 2 | Print the user button state (Pressed or Released) |
| 3 | Print uptime in milliseconds |
| 4 | Print how many keys have been pressed |
| h | Print the menu |

Any other key prints an unknown command message.

## Example session (PuTTY)

```
>1
Blink Paused
>1
Blink Resumed
>2
Button : Released
>3
Uptime: 16903 ms
>4
Commands run : 4
>5
Unknown command, press h for menu options
```

## Key Concepts

- HAL_UART_Receive_IT starts listening for one byte in the background without blocking the program
- It can only listen to one byte at a time so the callback is necessary in order to call it again to listen for the next key
- HAL_UART_RxCpltCallback is then called by HAL once a byte arrives. This in turn sets the flag and restarts the cycle of listening for a new command
- rx_byte holds the received key and rx_flag tells the main loop once a new key has arrived
- rx_byte and rx_flag must both be volatile because they are both shared and accessed by the interrupt and main loop
- The LED blinks by comparing HAL_GetTick() with the time of the last toggle so the loop is never waiting.

## Comparison to Polling mode

Using HAL_UART_Receive_IT receives the key inputs in the background. Unlike the polling version when waiting for a command it does'nt block the cpu. Instead it is running in the background waiting for a command. Due to this the main loop can keep on running which is why the LED can keep on blinking even when receiving a new command.HAL_UART_Transmit still blocks so a long print can still delay the blinking LED even if slightly. This will be attempted to be solved by using the following chapter which the main concept is DMA. 


