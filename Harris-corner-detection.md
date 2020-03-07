Welcome to the Harris-Corner-Detection wiki!

Performance Analysis:

As I do not have any GPU access, I was trying to do the performance analysis of the CPU
implementation of the Harris corner detection algorithm.

The performance analysis is done based on different image sizes and for two different gradient
methods. I have implemented Sobel and Roberts gradient methods. Sobel operator considers 9-pixel
values whereas Roberts cross method uses 4-pixel values to compute the gradient.

I have applied different image sizes to see how the performance (i.e., execution time) changes based
on different image sizes. All the other parameters of the algorithm are fixed during the analysis. Nonmaximum suppressions (NMS) window = 3, NMS window separation = 1, and gradient sum window
size for summing up the gradient products = 3.
To compute the execution time, I have considered the Monte Carlo approach generating 10 realizations of
execution times for each case and took the mean value of those. Figure 1 shows the result of
performance analysis.

The higher the image size, the larger the gap between execution
times of two different gradient methods. It means for high resolution images; Sobel operator would
be much slower than the Roberts cross operator. However, the corner detection performance is similar
in both operators. Roberts cross gradient operator performs well when the image is less noisy. In
this implementation, after Gaussian filtering, the image becomes less noisy and should perform well
using Roberts cross operator. Please check the result section.

To investigate the gradient operators, I have generated two corner detected images using two
gradient methods and keeping all the other parameters fixed. Other parameters are assigned as
Gaussian Std = 1.0, NMS threshold = 0.02, NMS window size = 7, NMS window separation = 5, Grad
sum window size = 3. It seems Roberts cross method performs better even though it took less
computation time. One reason could be that the image is less noisy and Gaussian filter is applied
before gradient computation.