# ST7701 Init sequence
For 376x960 display but with ST7701 controller, or for another size but with the same controller

> [!IMPORTANT] 
> hspi4.Init.DataSize = **SPI_DATASIZE_9BIT**
>> *Use 9 bit for ST7701 when 3 wire*


> [!NOTE]
> hspi4.Init.NSSPMode = **SPI_NSS_PULSE_DISABLE**
>> *if you use NSS hardware*

``` c++
void SendCmd(uint8_t cmd) {
	uint16_t packet = (0 << 8) | cmd;
	HAL_SPI_Transmit(&hspi4, (uint8_t*) &packet, 1, HAL_MAX_DELAY);
}

void SendData(uint8_t data) {
	uint16_t packet = (1 << 8) | data;
	HAL_SPI_Transmit(&hspi4, (uint8_t*) &packet, 1, HAL_MAX_DELAY);
}
```


``` c++
void ST7701_Init() {
	HAL_GPIO_WritePin(RST_GPIO_Port, RST_Pin, 1);
	HAL_Delay(10);
	HAL_GPIO_WritePin(RST_GPIO_Port, RST_Pin, 0);
	HAL_Delay(120);
	HAL_GPIO_WritePin(RST_GPIO_Port, RST_Pin, 1);
	HAL_Delay(120);
	SendCmd(0x11);
	HAL_Delay(120);

	SendCmd(0xFF);
	SendData(0x77);
	SendData(0x01);
	SendData(0x00);
	SendData(0x00);
	SendData(0x13);
	SendCmd(0xEF);
	SendData(0x08);
	SendCmd(0xFF);
	SendData(0x77);
	SendData(0x01);
	SendData(0x00);
	SendData(0x00);
	SendData(0x10);
	SendCmd(0xC0);
	SendData(0x77);
	SendData(0x00);
	SendCmd(0xC1);
	SendData(0x0C);
	SendData(0x0C);
	SendCmd(0xC2);
	SendData(0x27);
	SendData(0x0A);
	SendCmd(0xCC);
	SendData(0x10);
	SendCmd(0xB0);
	SendData(0x00);
	SendData(0x0C);
	SendData(0x19);
	SendData(0x0B);
	SendData(0x0F);
	SendData(0x06);
	SendData(0x05);
	SendData(0x08);
	SendData(0x08);
	SendData(0x1F);
	SendData(0x04);
	SendData(0x11);
	SendData(0x0F);
	SendData(0x26);
	SendData(0x2F);
	SendData(0x1D);
	SendCmd(0xB1);
	SendData(0x00);
	SendData(0x17);
	SendData(0x19);
	SendData(0x0F);
	SendData(0x12);
	SendData(0x05);
	SendData(0x05);
	SendData(0x08);
	SendData(0x07);
	SendData(0x1F);
	SendData(0x03);
	SendData(0x10);
	SendData(0x10);
	SendData(0x27);
	SendData(0x2F);
	SendData(0x1D);
	SendCmd(0xFF);
	SendData(0x77);
	SendData(0x01);
	SendData(0x00);
	SendData(0x00);
	SendData(0x11);
	SendCmd(0xB0);
	SendData(0x25);
	SendCmd(0xB1);
	SendData(0x76);
	SendCmd(0xB2);
	SendData(0x81);
	SendCmd(0xB3);
	SendData(0x80);
	SendCmd(0xB5);
	SendData(0x4E);
	SendCmd(0xB7);
	SendData(0x85);
	SendCmd(0xB8);
	SendData(0x20);
	SendCmd(0xC1);
	SendData(0x78);
	SendCmd(0xC2);
	SendData(0x78);
	SendCmd(0xD0);
	SendData(0x88);
	SendCmd(0xE0);
	SendData(0x00);
	SendData(0x00);
	SendData(0x02);
	SendCmd(0xE1);
	SendData(0x02);
	SendData(0x8C);
	SendData(0x04);
	SendData(0x8C);
	SendData(0x01);
	SendData(0x8C);
	SendData(0x03);
	SendData(0x8C);
	SendData(0x00);
	SendData(0x44);
	SendData(0x44);
	SendCmd(0xE2);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);
	SendCmd(0xE3);
	SendData(0x00);
	SendData(0x00);
	SendData(0x33);
	SendData(0x33);
	SendCmd(0xE4);
	SendData(0x44);
	SendData(0x44);
	SendCmd(0xE5);
	SendData(0x09);
	SendData(0xD2);
	SendData(0x35);
	SendData(0x8C);
	SendData(0x0B);
	SendData(0xD4);
	SendData(0x35);
	SendData(0x8C);
	SendData(0x05);
	SendData(0xCE);
	SendData(0x35);
	SendData(0x8C);
	SendData(0x07);
	SendData(0xD0);
	SendData(0x35);
	SendData(0x8C);
	SendCmd(0xE6);
	SendData(0x00);
	SendData(0x00);
	SendData(0x33);
	SendData(0x33);
	SendCmd(0xE7);
	SendData(0x44);
	SendData(0x44);
	SendCmd(0xE8);
	SendData(0x08);
	SendData(0xD1);
	SendData(0x35);
	SendData(0x8C);
	SendData(0x0A);
	SendData(0xD3);
	SendData(0x35);
	SendData(0x8C);
	SendData(0x04);
	SendData(0xCD);
	SendData(0x35);
	SendData(0x8C);
	SendData(0x06);
	SendData(0xCF);
	SendData(0x35);
	SendData(0x8C);
	SendCmd(0xEB);
	SendData(0x00);
	SendData(0x01);
	SendData(0xE4);
	SendData(0xE4);
	SendData(0x44);
	SendData(0x00);
	SendCmd(0xED);
	SendData(0x77);
	SendData(0x66);
	SendData(0x55);
	SendData(0x44);
	SendData(0xCA);
	SendData(0xF1);
	SendData(0x03);
	SendData(0xBF);
	SendData(0xFB);
	SendData(0x30);
	SendData(0x1F);
	SendData(0xAC);
	SendData(0x44);
	SendData(0x55);
	SendData(0x66);
	SendData(0x77);
	SendCmd(0xEF);
	SendData(0x10);
	SendData(0x0D);
	SendData(0x04);
	SendData(0x08);
	SendData(0x3F);
	SendData(0x1F);
	SendCmd(0xFF);
	SendData(0x77);
	SendData(0x01);
	SendData(0x00);
	SendData(0x00);
	SendData(0x00);

	SendCmd(0x3A);
	SendData(0x50);

	SendCmd(0x36);
	SendData(0x00);

	SendCmd(0x11);
	HAL_Delay(120);
	SendCmd(0x29);
}

```
