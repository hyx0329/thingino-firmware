# Notes

- Model: LY-SM-YT40
- Vendor: Linkintec

## Pin configurations

- sensors
    - sensor 0(with PTZ)
        - mis4001
        - reset_gpio 92
        - cim_gpio 93 (mclk 2)
        - video_interface 1
        - ir 99
        - ircut 66 67
    - sensor 1(w/o PTZ)
        - mis4001
        - reset_gpio 91
        - cim_gpio 94 (mclk 1)
        - video_interface 0
        - ir 114
        - ircut 68 69
- motors
    - pins: N1,N2,N3,N4,N6, N6 for common power
    - driven by ULN2803
    - horizonal
        - physically it's 112 111 110 109
    - vertical
        - physically it's 108 107 106 105
        - should be reversed to fix the direction
            - 105 106 107 108
- misc gpios
    - reset button: 102
    - call button: 39
    - red led: 103
    - green led: 101
    - white light: 100
    - speaker: gpio 63 for AMP enable, low active
    - Card detection: 70
    - WLAN power: 122
