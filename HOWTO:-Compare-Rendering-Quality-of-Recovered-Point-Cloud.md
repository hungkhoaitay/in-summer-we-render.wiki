1. Use `ply_to_png` to convert the PNG to a PNG using the default viewpoint.  The background color should be set to (128, 128, 128).  The width and height should be set so that we have very little "gray" space around the captured avatar.

2. Use [`ImageMagick`](https://imagemagick.org/script/compare.php) to compare:
```
$ magick compare -metric PSNR original.png reconstructed.png difference.png
$ magick compare -metric SSIM original.png reconstructed.png difference.png
```
where `original.png` is the image of the original point cloud and `reconstructed.png` is the image of the reconstructed point cloud.

3. What to compare?  We consider the following point clouds:

- X. Original uncompressed point cloud: These are downloaded from 8i.
- Y. Compressed-decompressed point cloud: These are compressed and then uncompressed using VPCC default test configuration.  (Can be downloaded from this [Google Drive](https://drive.google.com/folderview?id=11ulHbZBr5mSbU6UscQa7X0j4OQy57vKw) under `<sequence>/no_drop` directory)
- Z. Recovered point cloud: E.g., Interpolated point cloud (e.g., recovered Y2 from Y1 and Y3)

Calculating PSNR(X, Y) and SSIM(X, Y) gives as the baseline.  The error introduced here are only due to compression artifacts.

Calculating PSNR(X, Z) and SSIM(X, Z) tells us how good our recovery algorithm is.  Ideally, these values should be as close to PSNR(X, Y) and SSIM(X, Z) as possible.

So, for each frame i, we get two values each for PSNR and SSIM.  Denote them as:
PSNR(Xi, Yi), SSIM(Xi, Yi), PSNR(Xi, Zi), and SSIM(Xi, Zi).  

Now, we repeat i for each frame in the point cloud sequence (skipping the first and the last frame in the sequence since we can't get the previous/next frame).

Then, we repeat for each of the four point cloud sequence: `loot`, `longdress`, `redandblack`, `soldier`.