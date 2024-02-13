https://web.stanford.edu/class/cs25/


```python
import cv2
import numpy as np
def smart_mean_and_sd(vals):
    num_iter = 1
    for i in range(num_iter):
        mean = np.mean(vals, axis=0)
        std = np.std(vals, axis=0)
    return mean, std
img = cv2.imread("20240209_173203_Tran-sideway/modelImage.png", cv2.IMREAD_UNCHANGED)
alpha = img[:, :, 3]
# convert to LAB
img = img[..., :3]
# blur the image to reduce noise
# img = cv2.GaussianBlur(img, (5, 5), 0) # might not be necessary
lab = cv2.cvtColor(img, cv2.COLOR_BGR2LAB)
eyebrows = lab[alpha == 255]
# find the mean and standard deviation of each channel
# mean = np.mean(eyebrows, axis=0)
# std = np.std(eyebrows, axis=0)
mean, std = smart_mean_and_sd(eyebrows)
# mean_RGB = cv2.cvtColor(np.uint8([[mean]]), cv2.COLOR_LAB2BGR)[0][0]
hard_alpha = np.zeros_like(alpha)
# set hard_alpha to 255 where the pixel of eyebrows is lower than mean - std
for i in range (lab.shape[0]):
    for j in range (lab.shape[1]):
        if lab[i][j][0] < mean[0] and alpha[i][j] == 255:
            hard_alpha[i][j] = 255
# save hard_alpha
cv2.imwrite("20240209_173203_Tran-sideway/hard_alpha.png", hard_alpha.astype(np.uint8))
# calculate the euclidean distance from the mean
distance = np.linalg.norm(lab - mean, axis=2)
# divide by the L2 norm of the standard deviation
distance /= np.linalg.norm(std)
norm_min = 0.5
norm_max = 2.0
alpha_scale = np.copy(distance)
alpha_scale = np.clip(alpha_scale, norm_min, norm_max)
alpha_scale = 1.0 - (alpha_scale - norm_min) / (norm_max - norm_min)
alpha = alpha.astype(np.float32) * alpha_scale
alpha = np.clip(alpha, 0, 255).astype(np.uint8)
# use the maximum of the alpha channel and hard_alpha
alpha = np.maximum(alpha, hard_alpha)
# blur the alpha channel
alpha = cv2.GaussianBlur(alpha, (25, 25), 0)
# save the alpha
cv2.imwrite("20240209_173203_Tran-sideway/alpha.png", alpha)
# add the alpha channel back to the image
img = cv2.imread("20240209_173203_Tran-sideway/modelImage.png", cv2.IMREAD_UNCHANGED)
img[..., 3] = alpha
cv2.imwrite("20240209_173203_Tran-sideway/modelImage_alpha.png", img)
```



```c++
void StatModelMeanColor(cv::Mat &img,MakeupTransferRGB &transRGB)
{
	uint8_t *pData = img.data;
	int nPixel = img.cols*img.rows;
	int sum = 0;
	transRGB.srcMeanB =0;
	transRGB.srcMeanG =0;
	transRGB.srcMeanR =0;
	cv::Mat mask = cv::Mat::zeros(img.size(), CV_8UC1);
	auto maskData = mask.data;
	std::vector<cv::Vec4d> colorDataVec;
	for (int i = 0; i < nPixel; i++)
	{
		if (pData[3] > 1 && pData[3] < 254)
		//if (pData[3] ==0)
		{
			transRGB.srcMeanR += pData[0];
			transRGB.srcMeanG += pData[1];
			transRGB.srcMeanB += pData[2];
			sum += 1;
			maskData[i] = 255;
			const double illum = pData[0] * 0.299 + pData[1] * 0.587 + pData[2] * 0.114;
			colorDataVec.push_back(cv::Vec4d(pData[0], pData[1], pData[2], illum));
		}
		pData+=4;
	}
	sum*=255;
	if(sum>0)
	{
		transRGB.srcMeanR = transRGB.srcMeanR/sum;
		transRGB.srcMeanG = transRGB.srcMeanG/sum;
		transRGB.srcMeanB = transRGB.srcMeanB/sum;
	}
	auto vals = NColourCorrectionTools::CalcAverageColourInMask(img, mask, 1) / 255;
	transRGB.srcMeanR = (float)vals[0];
	transRGB.srcMeanG = (float)vals[1];
	transRGB.srcMeanB = (float)vals[2];
	transRGB.srcMeanR = (float)215 / 255;
	transRGB.srcMeanG = (float)186 / 255;
	transRGB.srcMeanB = (float)173 / 255;
	// sort color data by illum
	std::sort(colorDataVec.begin(), colorDataVec.end(), [](const cv::Vec4b& a, const cv::Vec4b& b) { return a[3] > b[3]; });
	// get the averate color of the top 10% illum
	int top10 = int(colorDataVec.size() * 0.1);
	double sumR = 0, sumG = 0, sumB = 0;
	for (int i = 0; i < top10; i++)
	{
        sumR += colorDataVec[i][0];
        sumG += colorDataVec[i][1];
        sumB += colorDataVec[i][2];
    }
	transRGB.srcMeanR = (float)sumR / (top10 * 255);
	transRGB.srcMeanG = (float)sumG / (top10 * 255);
	transRGB.srcMeanB = (float)sumB / (top10 * 255);
	/*cv::Mat imgBGRA;
	cv::cvtColor(img, imgBGRA, cv::COLOR_RGBA2BGRA);
	cv::imwrite("modelImage.png", imgBGRA);*/
}
```

