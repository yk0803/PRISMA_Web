# Protecting Online Face Images from Unauthorized Machine Learning

Many people casually post face images on the Web and on social networks, where these images can be collected and used to train facial recognition (FR) models without consent. This exposure creates a significant privacy risk as it enables identity linkage and profiling. To tackle this issue, we present PRISMA (\emph{Perceptually Robust Iterative Similarity Momentum Attack}), a face image protection method that generates adversarially perturbed but perceptually imperceptible images before upload. PRISMA operates in two stages: it computes class-wise target features for each identity, and then applies a momentum-based optimization procedure under a signal-to-noise ratio constraint to produce protected images whose embeddings move toward stable, non-representative targets. Unauthorized FR models trained on these protected images learn feature-space representations that do not transfer to clean unseen images, thus preventing image-based profiling. In our evaluation, PRISMA reduced the accuracy of unauthorized FR below $26.28\%$ in several FR architectures and a commercial system, while maintaining the imperceptibility to perturbations high.

# MTF Dataset
We have used the MTF data set, which contains 5246 images with a distinct distribution of celebrities' image faces that emerged across different labels.

Get the Dataset
The MTF data set can be accessed through the following link

https://sobigdata.d4science.org/catalogue-sobigdata?path=/dataset/multi-task_faces_mtf_dataset

# Minors Dataset
Along with that, we have also compiled a dataset of underage public figures to add more images to the MTF dataset.

Get the Dataset
The minors dataset can be accessed through the following link

https://drive.google.com/drive/folders/1FaUx_nDxKmz_baxsC5C7pTT8_w2sGNI0?usp=sharing

# To execute the code, please follow these steps

# 1. Install the Required packages and libraries
      Provided in the Requirements.txt file
# 2. Stage 1: Train a Face Recognition model and Compute Target Features (use FR_Train.ipynb & Compute_Targets.ipynb)
      After you have downloaded the datasets and the models, and have installed the required libraries & packages,
      2.1. Open the IPython Notebook file named FR_Train.ipynb to train the initially required model
      2.1.1 Change the required paths
      2.1.2. Run the code
      2.2. Compute Target Features
      2.2.1. Change the paths
      2.2.2. Run the code
# 3. Stage 2: To protect the images (Use PRISMA.ipynb)
      After you have trained the model and computed the target features, we now protect the images
      1. Open the IPython Notebook file named PRISMA.ipynb to protect the images
      2. Change the required paths
      3. Set the parameters; we have already included the recommended parameter values
      4. Run the code to generate and save protected images
