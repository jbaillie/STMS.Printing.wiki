The Attached is code to write and encode RFID tags on a zebra printer

What I suggest you do first is goto

1. http://labelary.com/viewer.html and design you label 
2. take the code line from the website and create a string which you then use the funtions send string to printer. Ensure the printer name in the code matchs your printer name on you pc 
I am refering to this ZDesigner ZE500R-4 LH-300dpi ZPL must be your printer name
  STMS.Printing.Core.RawPrinterHelper.SendStringToPrinter("ZDesigner ZE500R-4 LH-300dpi ZPL", "^XA");

3. The first 3 commands in the example is to send numbers to the printer which used a barcode.
4. would love it if some show me how to base encode 96 bits and read it back but for the know the decimal is more than sufficent as I store the data in database
5. Hope this helps took me days of googling to create my first project
