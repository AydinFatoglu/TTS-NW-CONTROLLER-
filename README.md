# TTS Network Controller

A Python network monitor that announces connection-state changes and detected IP addresses through offline text-to-speech. It is useful on unattended or display-less Windows systems where an audible connectivity status is more practical than a visual indicator.

## Behavior

- Detects whether internet access is available
- Announces connection loss and recovery
- Reads local interface addresses when connectivity returns
- Repeats the current address periodically while online

## Requirements and usage

```powershell
pip install netifaces requests pyttsx3
python main.py
```

The current implementation performs a lightweight request to `example.com` as its connectivity test. A failed request can indicate DNS, proxy or captive-portal restrictions as well as a complete network outage.
