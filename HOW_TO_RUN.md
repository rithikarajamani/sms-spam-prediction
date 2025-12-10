# How to Run the Notebook and See Output

## Step-by-Step Guide

### 1. **Install Required Extensions in VS Code**
   - Press `Ctrl+Shift+X` to open Extensions
   - Install **"Python"** extension (by Microsoft)
   - Install **"Jupyter"** extension (by Microsoft)

### 2. **Install Python Packages**
   Open terminal in VS Code (`Ctrl+``) and run:
   ```bash
   pip install -r requirements.txt
   ```

### 3. **Select Python Kernel**
   - Open `sms_spam.ipynb` in VS Code
   - Click on **"Select Kernel"** button at the top right (or press `Ctrl+Shift+P` → type "Select Kernel")
   - Choose **Python 3.13.1** (or your Python interpreter)

### 4. **Run Individual Cells**

   **Method 1: Using the Play Button**
   - Hover over any code cell
   - Click the **▶️ Run Cell** button that appears on the left
   
   **Method 2: Using Keyboard Shortcuts**
   - Click inside a code cell
   - Press **`Shift+Enter`** to run the cell and move to next
   - Press **`Ctrl+Enter`** to run the cell and stay in place

### 5. **Run All Cells**
   - Click the **"Run All"** button at the top of the notebook
   - Or press `Ctrl+Shift+P` → type "Run All Cells"

### 6. **View Output**
   - Output appears **directly below each cell** after execution
   - You'll see:
     - Print statements
     - Variable values
     - Plots and visualizations
     - Error messages (if any)

## Visual Guide

```
┌─────────────────────────────────────┐
│  [▶️ Run Cell]  [▶️▶️ Run All]      │  ← Toolbar
├─────────────────────────────────────┤
│  In [1]: import pandas as pd        │  ← Code Cell
│         ...                         │
│  Out[1]: ✅ All libraries imported! │  ← Output appears here
├─────────────────────────────────────┤
│  In [2]: print("Hello")             │
│  Out[2]: Hello                      │  ← Output here
└─────────────────────────────────────┘
```

## Troubleshooting

### If you see "Select Kernel" error:
1. Click "Select Kernel" button
2. Choose your Python interpreter
3. If not listed, click "Enter interpreter path" and browse to your Python.exe

### If imports fail:
Run in terminal: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter ipykernel`

### If output doesn't show:
- Make sure the cell executed (check for `In [1]:` number)
- Scroll down to see output below the cell
- Check for errors in red text

## Quick Test

Try running Cell 1 (the imports cell):
1. Click inside Cell 1
2. Press `Shift+Enter`
3. You should see: "✅ All libraries imported successfully!" with version numbers


