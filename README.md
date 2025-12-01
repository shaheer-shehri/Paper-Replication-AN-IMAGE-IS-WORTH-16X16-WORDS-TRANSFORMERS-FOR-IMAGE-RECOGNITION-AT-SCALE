 Vision Transformer Paper Replication & Modular PyTorch Pipeline
Replicating “An Image Is Worth 16×16 Words” and Building Modular Computer Vision Tools

This repository contains my complete implementation of a Vision Transformer (ViT) from scratch—built by studying and replicating the concepts from the paper:
 “An Image Is Worth 16×16 Words: Transformers for Image Recognition at Scale”

Along the way, I also designed a modular deep learning pipeline using PyTorch that can be reused for any computer vision experiment.

Project Overview

This project demonstrates:

How Vision Transformers work internally

How to build patch embedding, self-attention, MLP blocks, and transformer layers from scratch

How to train a ViT from zero using PyTorch

How to apply transfer learning when data is limited

How to create modular, reusable training/test pipelines for any model

The goal was not just to train a model—but to understand every component behind ViTs and prove the concepts introduced in the original paper by replicating them step-by-step.

What I Built
1. Vision Transformer (From Scratch)

A complete implementation of:

Patch Embedding (16×16 patches)

Position Embeddings

Multi-Head Self-Attention

Feedforward MLP block

Transformer Encoder

Classification Head

All components follow the structure described in the original ViT paper.

2. Transfer Learning Experiment

Since my custom dataset had only ~300–400 images, I also implemented:

Loading pretrained ViT models

Fine-tuning only selected layers

Comparing performance with the scratch-trained model

This helped overcome small-dataset limitations and validated the benefits of pretrained transformers.

3. Modular PyTorch Training Framework

I created reusable modules and utilities that work with any neural network architecture:

engine.py: Training + evaluation loops

dataloaders.py: Generic dataloader builder

utils.py: Accuracy metrics, early stopping, saving/loading models

plots.py: Loss/accuracy visualization

model_builder.py: Custom model constructors

This modular style allows fast experiment iteration and clean project structure—useful for future CV and NLP projects.

What I Learned
🔬 1. Understanding Paper Replication

I learned how to carefully read research papers:

Breaking down model diagrams

Understanding architecture design choices

Translating equations into PyTorch code

Validating paper claims through reproducible experiments

This project taught me how research works beyond theory.

2. Building Neural Network Architectures

Implemented all core components manually:

Linear layers

Multi-Head Attention

Layer Norm

Residual connections

Patch flattening

Positional embeddings

This deepened my understanding of how transformers process images.

3. Practical Computer Vision Engineering

Using PyTorch + Torchvision, I learned:

Dataset loading and augmentation

Mini-batch training

Loss curve visualization

GPU utilization

Transfer learning strategies

Debugging CV pipelines

🛠 Tech Stack

Python

PyTorch

Torchvision

NumPy

Pandas

Matplotlib

Google Colab
