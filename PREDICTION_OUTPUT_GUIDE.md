# Where to Find Prediction Outputs

## 📍 Output Locations

### 1. **Model Evaluation Output** (Cell 13)
After running Cell 13, you'll see:
- **Accuracy score** (e.g., "Accuracy: 0.9850 (98.50%)")
- **Classification Report** with precision, recall, F1-score
- **Confusion Matrix** (text and visual chart)
- **Visualization**: A heatmap chart showing the confusion matrix

**Location**: Output appears directly below Cell 13

### 2. **Prediction Output** (Cell 15)
After running Cell 15, you'll see:
- **6 test messages** with predictions
- **Prediction result** for each (SPAM ⚠️ or HAM ✅)
- **Confidence scores** showing percentage for Ham and Spam

**Location**: Output appears directly below Cell 15

Example output:
```
==================================================
PREDICTION OUTPUT
==================================================

🔮 Testing predictions on sample messages:

1. Message: "Congratulations! You've won a $1000 prize! Click here to claim."
   Prediction: SPAM ⚠️
   Confidence: Ham 2.45% | Spam 97.55%
--------------------------------------------------
```

### 3. **Your Custom Prediction** (Cell 17)
After editing Cell 17 with your message and running it:
- **Your message** displayed
- **Prediction result** (SPAM or HAM)
- **Confidence scores** for both categories

**Location**: Output appears directly below Cell 17

## 📥 Do You Need to Load a CSV File?

### Option 1: Use Real Dataset (Recommended)
1. **Download the dataset:**
   - Visit: https://archive.ics.uci.edu/ml/datasets/sms+spam+collection
   - Or direct download: https://archive.ics.uci.edu/ml/machine-learning-databases/00228/smsspamcollection.zip
   
2. **Extract and place the file:**
   - Extract the zip file
   - Find `SMSSpamCollection` file (no extension)
   - Rename it to `spam.csv` OR keep as `SMSSpamCollection`
   - Place it in: `D:\Learning\spam-sms-project\`

3. **Run Cell 5** - It will automatically detect and load the file

### Option 2: Use Sample Data (For Testing)
- If no CSV file is found, Cell 5 will **automatically create sample data**
- You can test the notebook immediately without downloading anything
- Sample data includes 5 messages (3 ham, 2 spam)

## 🚀 How to Run and See Outputs

1. **Run all cells in order:**
   - Click "Run All" button at the top
   - Or run each cell sequentially (Shift+Enter)

2. **Outputs appear:**
   - **Below each code cell** after execution
   - Look for `Out [X]:` sections
   - Scroll down if you don't see output immediately

3. **Check these cells for outputs:**
   - **Cell 5**: Dataset info and statistics
   - **Cell 9**: Feature extraction summary
   - **Cell 11**: Training confirmation
   - **Cell 13**: **Model evaluation results** ⭐
   - **Cell 15**: **Prediction outputs** ⭐
   - **Cell 17**: **Your custom predictions** ⭐

## 💡 Tips

- **If outputs don't show**: Make sure the cell executed (check for `In [X]:` number)
- **If you see errors**: Check that all previous cells ran successfully
- **To re-run**: Click the cell and press Shift+Enter again
- **To clear outputs**: Right-click → "Clear Outputs"



