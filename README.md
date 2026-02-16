This project explores the use of deep learning to automatically identify glacier regions 
from multispectral satellite images. Following the two phases of the GlacierHack 2025 
challenge, the work begins with a binary segmentation model based on a U-Net archi- 
tecture to separate glacier areas from non–glacier terrain. It then extends to a four–class 
segmentation model using a U-Net with a ResNet–34 encoder to distinguish back- 
ground, clean ice, debris–covered glacier, and glacial lakes. The models were trained 
on 125 satellite tiles, and an 80:20 train–validation split was used. Since some classes, 
especially glacial lakes, were extremely rare, techniques such as weighted loss functions, 
patch sampling, and Dice/Tversky–based optimization were applied to improve learning.
