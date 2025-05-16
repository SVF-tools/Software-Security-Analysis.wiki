## 5. – Run with PyCharm

[PyCharm](https://www.jetbrains.com/pycharm/) is a powerful Python IDE. This section explains how to set up your project and work with `pysvf` using PyCharm on **Linux/macOS** and **Windows (via Docker)**.

---

### Install PyCharm

- Download and install the Community or Professional edition from the official website:  
  👉 [https://www.jetbrains.com/pycharm/download](https://www.jetbrains.com/pycharm/download)

---

### Install Required Python Packages

If you're using **Linux or macOS**, you can install `pysvf` directly in PyCharm terminal:

```
python3 -m pip install pysvf -i https://test.pypi.org/simple/
```


For Windows users, follow these steps to configure PyCharm with Docker:

1. Navigate to **File > Settings > Project > Python Interpreter**
2. Click **Add Interpreter** and select **On Docker**
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-Configuration1.png|width=800px]]

3. Select **Pull or use existing**, enter **svf-tools/software-security-analysis** in the **Image tag** field, then click **Next**
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-Configuration2.png|width=800px]]

4. If no errors appear in the output field, click **Next**
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-Configuration3.png|width=800px]]

5. Click **Create** to finish the setup
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-Configuration4.png|width=800px]]

6. Return to the Python Interpreter settings. If you see **Remote Python 3.10.17 Docker(svf-tools/software-security-analysis)**, the configuration was successful
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-Configuration5.png|width=800px]]

