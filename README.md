# TinyLLaMA Domain-Specific Fine-Tuning with LoRA

This repository contains a Google Colab notebook demonstrating **domain-specific fine-tuning of TinyLLaMA using LoRA (Low-Rank Adaptation)**, followed by **merging the LoRA adapter into the base model** and **running inference from the merged standalone model**.

The approach enables efficient adaptation of a large language model to a specific domain while keeping compute and memory requirements low.

---

## 🔗 Colab Notebook

👉 Open and run the notebook here:  
https://colab.research.google.com/drive/1g-vf2IAcV8H7VnOtNGGLGd9t2FUFjBs9?usp=sharing

---

## 🧠 What This Notebook Does

- Uses **TinyLLaMA (1.1B)** as the base model  
- Applies **LoRA-based fine-tuning** on domain-specific data  
- Trains only lightweight adapter weights instead of full model parameters  
- Merges LoRA adapters into the base model to create a **single deployable model**  
- Runs inference from the merged model without requiring PEFT or LoRA at runtime  

---

## 📦 Base Model

