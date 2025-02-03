To generate a QR code that contains a URL (and will redirect users to a product page when scanned), you can use various libraries for different programming languages. Below are examples in C#, Java, Python, and Node.js:

### 1. **C# Example (Using ZXing.Net)**
You'll need to install the `ZXing.Net` library to generate the QR code.

#### Steps:
1. Install the ZXing.Net NuGet package:
   ```
   Install-Package ZXing.Net
   ```

2. C# code to generate a QR code:
```csharp
using System;
using ZXing;
using System.Drawing;

class Program
{
    static void Main()
    {
        string url = "https://www.example.com/product/12345";  // The URL of the product
        var barcodeWriter = new BarcodeWriter()
        {
            Format = BarcodeFormat.QR_CODE,
            Options = new ZXing.Common.EncodingOptions
            {
                Width = 300,
                Height = 300
            }
        };

        Bitmap qrCodeImage = barcodeWriter.Write(url);

        // Save the image to a file
        qrCodeImage.Save("product_qr_code.png");

        Console.WriteLine("QR code generated and saved as product_qr_code.png");
    }
}
```

### 2. **Java Example (Using ZXing Library)**

First, you need to add the ZXing library to your project.

#### Steps:
1. Add ZXing to your project (using Maven):
```xml
<dependency>
    <groupId>com.google.zxing</groupId>
    <artifactId>core</artifactId>
    <version>3.3.0</version>
</dependency>
```

2. Java code to generate a QR code:
```java
import com.google.zxing.BarcodeFormat;
import com.google.zxing.EncodeHintType;
import com.google.zxing.MultiFormatWriter;
import com.google.zxing.common.BitMatrix;
import com.google.zxing.WriterException;

import javax.imageio.ImageIO;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.File;
import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

public class QRCodeGenerator {

    public static void main(String[] args) throws WriterException, IOException {
        String url = "https://www.example.com/product/12345";  // The URL of the product
        int width = 300;
        int height = 300;
        String filePath = "product_qr_code.png";

        MultiFormatWriter writer = new MultiFormatWriter();
        Map<EncodeHintType, Object> hints = new HashMap<>();
        BitMatrix bitMatrix = writer.encode(url, BarcodeFormat.QR_CODE, width, height, hints);

        // Create an image from the BitMatrix
        BufferedImage image = new BufferedImage(width, height, BufferedImage.TYPE_INT_RGB);
        image.createGraphics();
        Graphics2D graphics = (Graphics2D) image.getGraphics();
        graphics.setColor(Color.WHITE);
        graphics.fillRect(0, 0, width, height);
        graphics.setColor(Color.BLACK);

        for (int i = 0; i < width; i++) {
            for (int j = 0; j < height; j++) {
                if (bitMatrix.get(i, j)) {
                    image.setRGB(i, j, Color.BLACK.getRGB());
                }
            }
        }

        ImageIO.write(image, "PNG", new File(filePath));
        System.out.println("QR code generated and saved as product_qr_code.png");
    }
}
```

### 3. **Python Example (Using `qrcode` Library)**

First, install the `qrcode` library:
```bash
pip install qrcode[pil]
```

#### Python code to generate a QR code:
```python
import qrcode

# URL of the product
url = "https://www.example.com/product/12345"

# Create a QR Code
qr = qrcode.QRCode(
    version=1,
    error_correction=qrcode.constants.ERROR_CORRECT_L,
    box_size=10,
    border=4,
)

qr.add_data(url)
qr.make(fit=True)

# Create an image from the QR code
img = qr.make_image(fill='black', back_color='white')

# Save the image
img.save("product_qr_code.png")

print("QR code generated and saved as product_qr_code.png")
```

### 4. **Node.js Example (Using `qrcode` Package)**

First, install the `qrcode` package:
```bash
npm install qrcode
```

#### Node.js code to generate a QR code:
```javascript
const QRCode = require('qrcode');

const url = 'https://www.example.com/product/12345';  // The URL of the product

QRCode.toFile('product_qr_code.png', url, {
  color: {
    dark: '#000000',
    light: '#ffffff'
  }
}, (err) => {
  if (err) throw err;
  console.log('QR code generated and saved as product_qr_code.png');
});
```

### Summary:
These are the steps for generating a QR code that links to a product page in each of the four languages. After scanning the QR code, the user will be redirected to the specified URL. Make sure you replace `https://www.example.com/product/12345` with the actual product URL.