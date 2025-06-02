# Configuring Python Interpreter in PyCharm

This guide will walk you through setting up a Python interpreter in PyCharm using Docker.

## Step 1: Add Docker Interpreter
1. Open PyCharm Settings
2. Navigate to Python Interpreter settings
3. Click "Add Interpreter" 
4. Select "On Docker"

[[https://github.com/MingxiuWang/Software-Security-Analysis/blob/slides/images/Python-Configuration1.png|width=800px]]

## Step 2: Configure Docker Image
1. Select "Pull or use existing"
2. Enter "svftools/software-security-analysis" in the "Image tag" field
3. Click "Next"

[[https://github.com/MingxiuWang/Software-Security-Analysis/blob/slides/images/Python-Configuration2.png|width=800px]]

## Step 3: Complete Setup
1. Verify there are no error messages in the output
2. Click "Next" to proceed

[[https://github.com/MingxiuWang/Software-Security-Analysis/blob/slides/images/Python-Configuration3.png|width=800px]]

## Step 4: Finalize Configuration
1. Click "Create" to finish the setup

[[https://github.com/MingxiuWang/Software-Security-Analysis/blob/slides/images/Python-Configuration4.png|width=800px]]

## Verification
When successfully configured, you should see your interpreter listed as:
"Remote Python 3.10.17 Docker(svftools/software-security-analysis)"

[[https://github.com/MingxiuWang/Software-Security-Analysis/blob/slides/images/Python-Configuration5.png|width=800px]]