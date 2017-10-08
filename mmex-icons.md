How to create new scalable built-in into c++ code icons:
1. Open any svg image in Inkscape. For example this one: <img src="https://openclipart.org/image/32px/svg_to_png/222588/cash1.png&disposition=attachment" alt="Money" title="Money by  mfdzg ( https://openclipart.org/user-detail/mfdzg )" /> [link](https://openclipart.org/detail/222588/money) 

 1.1 Open also [link](https://raw.githubusercontent.com/moneymanagerex/moneymanagerex/master/graphics/savings_acc.svg) or ![Heart](https://openclipart.org/image/32px/svg_to_png/21281/pixabella-Red-Glossy-Valentine-Heart.png) [link](https://openclipart.org/detail/21281/red-glossy-valentine-heart) SVG image.

  1.2 Select then copy a heart from image above.

   1.3 Past the heart into main image. It will looks like this: <img src="https://github.com/moneymanagerex/Art/blob/master/PC/SVG/cash_account.svg" height="32" width="32">
 [link](https://github.com/moneymanagerex/Art/blob/master/PC/SVG/cash_account.svg)

2. Scale an svg image canvas to 48x48 (Shift+Ctrl+D) and scale objects to include them into the canvas.

3. Export into a raster (Shift+Ctrl+E)

 3.1 Save as four png images 16x16, 24x24, 32x32, 48x48 named cash, cash24, cash32, cash48

  3.2 (Optional) Open every image by The Gimp then revrite them itself as png.

4. Copy wxWidgets\misc\scripts\png2c.py into the same folder

 4.1 Run the Python ctript in command shell:
~~~~~
       png2c.py cash.png >cash_png.h
       png2c.py cash24.png >>cash_png.h
       png2c.py cash32.png >>cash_png.h
       png2c.py cash48.png >>cash_png.h
~~~~~ 
TBC