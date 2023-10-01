## Step 1: PCB fabrication
Download the PCB files from the release directory.  
Order the PCB from any PCB service such as [JlcPcb](https://jlcpcb.com/). Default settings can be used just make sure PCB thickness is 1.6mm.  
Order the following BOM parts:
|  |Part|Footprint|Qty|Sourcing link
|--|--|--|--|--|
1|Resistor 0R|0603|17|[DigiKey](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0402ZT0R00/1756905), [Aliexpress](https://www.aliexpress.com/item/1005001793547200.html) (Select: 0R)
2|Resistor 100K|0603|2|[DigiKey](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0402ZT0R00/1756905), [Aliexpress](https://www.aliexpress.com/item/1005001793547200.html)  (Select 100K)
3|1N5817 Schottky diode|SMA|2|[DigiKey](https://www.digikey.com/en/products/detail/diodes-incorporated/B130L-13-F/749951), [Aliexpress](https://www.aliexpress.com/item/1005005308490295.html)
4|ESP32 module|DEVKIT V1|1|[Amazon](https://www.amazon.com/ACEIRMC-Development-Dual-Mode-Microcontroller-Integrated/dp/B09YY6W3KD/ref=sr_1_5?crid=3VLKN3FC5CPF0&keywords=esp32%2Bdev%2Bkit%2Bv1%2Busb%2Bc&qid=1696149079&sprefix=esp32%2Bdev%2Bkit%2Bv1%2Busb%2Bc%2Caps%2C186&sr=8-5&th=1), [Aliexpress](https://www.aliexpress.com/item/4000064597840.html)  (Select: CH340C-TYPEC 30P)
5|Relay HF32FV-G|HF32FV|2|[DigiKey](https://www.digikey.com/en/products/detail/american-zettler/AZ7709T-1AE-5DEF/14307513), [Aliexpress](https://www.aliexpress.com/item/1005004425017904.html)  (Select: HF32FV-G-5-HSTF(590)
6|FET AO3416|SOT-23-3|2|[DigiKey](https://www.digikey.com/en/products/detail/alpha-omega-semiconductor-inc/ao3416/1855783), [Aliexpress](https://www.aliexpress.com/item/1005004112532441.html)  (Select: AO3416)
7|Pin Header 2pos|2.54mm|2|[DigiKey](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/61300211121/4846823), [Aliexpress](https://www.aliexpress.com/item/10000247009847.html)  (Select:  1X2Pin (50PCS))
8|Terminal Block 2Pos|5.08mm|2|[DigiKey](https://www.digikey.com/en/products/detail/amphenol-anytek/VI0221520000G/2261274), [Aliexpress](https://www.aliexpress.com/item/32478063452.html)
9|DB25 Female|DSUB-25|1|[DigiKey](https://www.digikey.com/en/products/detail/assmann-wsw-components/A-DF-25-A-KG-T2S/1241816), [Aliexpress](https://www.aliexpress.com/item/1005005487167700.html)  (Select: 25P Female)
10|AudioJack PJ-320A 4Pos|3.5mm|1|[Amazon](https://www.amazon.com/Fielect-Connector-Mounting-Socket-Headphone/dp/B0833314VD/ref=sr_1_2?crid=FCR80O82UW3G&keywords=pj-320d&qid=1696148775&refresh=1&sprefix=pj-320d%2Caps%2C272&sr=8-2&th=1), [Aliexpress](https://www.aliexpress.com/item/1005002436871549.html)  (Select  PJ-320D DIP)