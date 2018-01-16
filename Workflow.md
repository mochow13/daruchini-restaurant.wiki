> ## 10 January 2013

### Overview:
* Significantly tested - `banolota.png`, `komola.jpg`, `komola5.jpg`, `komola-cam.jpg`, `komola-cam-dpi-changed.jpg`, `unnamed.png`.
* ocr.py - tesseract with pytesseract, input - image file, output - text. The resource used is [this](www.pyimagesearch.com/2017/07/10/using-tesseract-ocr-python/) one.
* `pytest.py` - segments by lines/words and use the `ocr.py` as function defined as `ocrpy`.
* `pytest.py` takes much more time than `ocr.py`.
* `pytest.py` seemed better for curved images like `komola.jpg`.
* `ocr.py` failed in curved sections of `komola.jpg`.
* Tested `--oem` modes of tesseract as described [here](https://github.com/tesseract-ocr/tesseract/wiki/Command-Line-Usage).
* Image quality matters big time, using _CamScanner_ gave a lot better output and better binarization.
* Best output for `komola-cam.jpg`.
* Changed dpi of `komola-cam.jpg` to `komola-cam-dpi-changed.jpg` which reduced time from 79s to 40s.
* Interestingly, changing the dpi gave correct output for some particular words which was not the case before changing dpi.
* Bengali '।' tends to be recognized as '1' or 'I'.
* Otsu binarization did not make any difference for the images we tested.
* dpi was changed to 300 and image size reduced.
* Different modes did not make much difference except --oem 0 took 10s less.
* `eng-input.jpg` took only 18s with a lower quality image and output.

**Basically, good quality images matter.**
<br>
<br>
> ## 17 January 2013
### Overview:
* Interesting things changed. Looks like the `.traineddata` file we were using for our recognition was not particularly suitable for speed. Then we found out that in cases of complex languages (like Bangla, of course), it is better to use the LSTM model with `.traineddata` found in 'tessdata_fast' folder in the Tesseract open source repository. The speed is, well, A LOT faster.
* This particular `.traineddata` has outputted better accuracy than the one we used from 'tessdata' folder in the repository. Perhaps because Machine Learning rocks.
* Done some preprocessing with `ImageMagic - textcleaner`. It needs more attention.
* Processing with `unpaper`. This is not giving expected results.
* A lot of stuffs can be done with these two tools.
* For the next few points, our input was `foysal-hangout-shadowed.jpg`.
* Tesseract is not doing the binarization quite well. Only Otsu Binarization is done before putting it into the recognition. Output: `tesseract-preprocessed.jpg`.
* Otsu Binarization seems to be okay for even lighting. But not for uneven cases. Output is same as the immediately previous one as Tesseract essentially does Otsu.
* Binarization with Sauvola Thresholding using `skimage` as in `sauvola-thresholding-test.py`. This is good for uneven lighting. Official documentation can be found [here](http://scikit-image.org/docs/dev/auto_examples/segmentation/plot_niblack_sauvola.html). Output: `sauvola-preprocessed.jpg`.
* Binarization using Gaussian Adaptive thresholding as in `testing-thresholding.py` which was okay but not quite promising. Output: `gaussian-adaptive-preprocessed.jpg`
* According to the various resources we found, Wolf Local Thresholding is the most accurate one. No direct library or Python implementation of this algorithm was found in the Internet. But we could manage to do the testing by C++ as in `binarize-wolf-jolion.cpp`. Output: `wolf-preprocessed.jpg`. Resource can be found [here](https://github.com/mochow13/binarizewolfjolion).
* Indeed Wolf seems slightly better than Sauvola. Further tests needed.
* We need to interface this C++ implementation of Wolf Thresholding with Python to make things smoother for us.