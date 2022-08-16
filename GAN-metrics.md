cross - reenactment

![image](https://user-images.githubusercontent.com/12607834/184784799-d81ba49c-2ff7-4f19-bcfa-cd2ffcdaa656.png)

self - reenactment

![image](https://user-images.githubusercontent.com/12607834/184787063-f4a8f5d8-50f6-4a0c-b771-e45a611a5c2e.png)

![image](https://user-images.githubusercontent.com/12607834/184788194-e44bd93a-bfdf-4039-8c7c-e9c20148698d.png)


## computable scores

### PSNR (Peak Signal-to-Noise Ratio)

### SSIM (Structural Similarity Index Measure)

```
from skimage.metrics import structural_similarity
```

theory:  https://www.youtube.com/watch?v=-i3NQ-by2b8


### LPIPS (Learned Perceptual Image Patch Similarity)

### orb_sim

```python
def orb_sim(im1, im2):
    orb = cv2.ORB_create()

    kp_a, desc_a = orb.detectAndCompute(im1, None)
    kp_b, desc_b = orb.detectAndCompute(im2, None)

    # bf matcher
    bf = cv2.BFMatcher(cv2.NORM_HAMMING, crossCheck=True)

    # perform matches
    matches = bf.match(desc_a, desc_b)

    similar_regions = [m for m in matches if m.distance < 50]
    if len(matches) == 0:
        return 0.
    return len(similar_regions) / len(matches)
```

### FID (Frechet Inception Distance)

![image](https://user-images.githubusercontent.com/12607834/184786602-6c3d4a23-8cf9-4098-b37b-3a908ff0a773.png)

https://www.youtube.com/watch?v=TJeeZFNXi9M

### IQA (image quality assessment metrics)

![image](https://user-images.githubusercontent.com/12607834/184787624-ba83bbe2-8cfc-4297-91f3-2c21d20fafbe.png)


### CSIM (just for face generation)
cosine similarity of fr embedding



## user preference scores

UMTN & UAPP (megaportraits)

![image](https://user-images.githubusercontent.com/12607834/184786293-c3ae96a5-e7cb-4d0d-9386-6b476ab5d45d.png)
