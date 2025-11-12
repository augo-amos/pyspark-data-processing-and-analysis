# Guide: Setting Up Spark with VS Code

### Step 0: Download and prep

--Create spark folder
`cd ~ mkdir spark`
`cd spark`

-- Download spark:
`wget https://downloads.apache.org/spark/spark-4.0.1/spark-4.0.1-bin-hadoop3.tgz`

--Extract:
`tar xvf spark-4.0.1-bin-hadoop3.tgz`

--Rename:
`mv spark-4.0.1-bin-hadoop3 spark`

### Step 1: Create a Virtual Environment

```bash
# Navigate to your spark directory
cd ~/spark

# Create a virtual environment named 'spark_env'
python3 -m venv spark_env

# Activate the virtual environment
source spark_env/bin/activate
```

**You'll know it's working when you see `(spark_env)` at the beginning of your command line.**

### Step 2: Install Required Packages

```bash
# Make sure your virtual environment is active (you should see spark_env)
# Install essential packages for Spark development
pip install pyspark jupyter ipykernel findspark

# These packages help VS Code work better with Spark
pip install pandas numpy matplotlib
```

### Step 3: Configure VS Code

1. **Install VS Code extensions:**
   - Python extension (by Microsoft)
   - Jupyter extension (by Microsoft)

2. **Open your project in VS Code:**
   ```bash
   # From your terminal (with virtual environment active)
   code ~/spark
   ```

3. **Set up the Python interpreter in VS Code:**
   - Press `Ctrl+Shift+P` (Cmd+Shift+P on Mac)
   - Type "Python: Select Interpreter"
   - Choose the one from your virtual environment: `~/spark/spark_env/bin/python`

### Step 4: Configure Environment Variables

Add these lines to your `~/.bashrc` file using `nano ~/.bashrc`:

```bash
# Add these lines at the end of ~/.bashrc
export SPARK_HOME=~/spark/spark
export PATH=$PATH:$SPARK_HOME/bin
export PYSPARK_PYTHON=~/spark/spark_env/bin/python
```

**Then apply the changes:**
```bash
source ~/.bashrc
```

### Step 5: Test Your Setup

Create a test file in VS Code called `test_spark.py`:

```python
import findspark
findspark.init()

from pyspark.sql import SparkSession

# Create a Spark session
spark = SparkSession.builder \
    .appName("TestApp") \
    .getOrCreate()

# Test with simple data
data = [("Alice", 1), ("Bob", 2), ("Charlie", 3)]
df = spark.createDataFrame(data, ["Name", "Value"])

print("Spark is working!")
df.show()

# Stop the session
spark.stop()
```

### Step 6: Run Your First Spark Program

In VS Code:
1. Open your `test_spark.py` file
2. Press `Ctrl+F5` (or click Run → Start Debugging)
3. You should see Spark output and your data table!

## Working with Virtual Environments - Important Notes

**Always activate your environment before working:**
```bash
cd ~/spark
source spark_env/bin/activate
```

**When you're done working:**
```bash
deactivate
```

**To install new packages:**
```bash
# Make sure environment is active first
source spark_env/bin/activate
pip install package_name
```

## Project Structure Recommendation

Organize your Spark projects like this:
```
~/spark/
├── spark_env/          # Virtual environment
├── spark/              # Spark installation
├── projects/
│   ├── project1/
│   ├── project2/
│   └── ...
└── data/               # Sample data files
```

## Common Issues and Solutions

**If Spark can't find Python:**
- Make sure `PYSPARK_PYTHON` is set correctly in your `.bashrc`
- Restart your terminal after modifying `.bashrc`

**If VS Code can't find the interpreter:**
- Manually select it using `Ctrl+Shift+P` → "Python: Select Interpreter"
- Choose the path: `~/spark/spark_env/bin/python`

**If you get permission errors:**
```bash
chmod +x ~/spark/spark_env/bin/python
```
