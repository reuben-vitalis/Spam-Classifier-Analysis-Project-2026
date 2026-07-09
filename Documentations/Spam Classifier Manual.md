{
  "nbformat": 4,
  "nbformat_minor": 0,
  "metadata": {
    "colab": {
      "provenance": []
    },
    "kernelspec": {
      "name": "python3",
      "display_name": "Python 3"
    },
    "language_info": {
      "name": "python"
    }
  },
  "cells": [
    {
      "cell_type": "markdown",
      "source": [
        "#Lab Manual: Build Your First AI Spam Filter\n",
        "Instructor Note: Today, we are diving into Natural Language Processing (NLP). We're going to train a Machine Learning model to read text messages and figure out if they are \"**Spam**\" (junk) ❌ or \"**Ham**\" (real messages) 🥪."
      ],
      "metadata": {
        "id": "zj3yCdEAKTSd"
      }
    },
    {
      "cell_type": "markdown",
      "source": [
        "**Step 1**: Import Our AI Toolkits.\n",
        "\n",
        "First, we need to bring in our heavy lifters. We'll use pandas to manage our data and scikit-learn (the industry standard for classical machine learning in Python) to build our AI brain."
      ],
      "metadata": {
        "id": "TqojRiNvKhlR"
      }
    },
    {
      "cell_type": "code",
      "source": [
        "import pandas as pd # For data manipulation (think of it as Excel on steroids)\n",
        "from sklearn.model_selection import train_test_split # To split our data into study material and test material\n",
        "from sklearn.feature_extraction.text import CountVectorizer # To turn words into numbers (math!)\n",
        "from sklearn.naive_bayes import MultinomialNB # The algorithm we will use to train\n",
        "from sklearn.metrics import accuracy_score, classification_report # To grade our AI's performance\n",
        "\n",
        "print(\"Toolkits loaded and ready to go!\")"
      ],
      "metadata": {
        "id": "zd9ooFGsKdNF"
      },
      "execution_count": null,
      "outputs": []
    },
    {
      "cell_type": "markdown",
      "source": [
        "**Step 2**: Create the Dataset\n",
        "\n",
        "AI needs data to learn! Usually, we load massive datasets from the web, but today we are using a custom \"Spam Dataset\" so we can see exactly how the AI learns from specific examples. <br>\n",
        "The Labels - \"Ham\" means a normal message, \"Spam\" means junk!"
      ],
      "metadata": {
        "id": "SVfVJskgK_sV"
      }
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "id": "vxfrYr2FKHvl"
      },
      "outputs": [],
      "source": [
        "\n",
        "# We create a dictionary with our text messages and their labels\n",
        "data = {\n",
        "    'text': [\n",
        "        \"Hey, are we still on for the bootcamp tomorrow?\", # Ham\n",
        "        \"WINNER!! Claim your free iPhone 15 now! Click here\", # Spam\n",
        "        \"Can you send me the Python curriculum notes?\", # Ham\n",
        "        \"URGENT: Your bank account has been locked. Reply to unlock.\", # Spam\n",
        "        \"Just finished the GraphRAG project, it looks amazing!\", # Ham\n",
        "        \"Congratulations! You've been selected for a $1000 gift card.\", # Spam\n",
        "        \"Let's grab coffee and review the pitch deck.\", # Ham\n",
        "        \"Double your crypto in 24 hours!!! Send Bitcoin now.\", # Spam\n",
        "        \"Did you push the latest code to GitHub?\", # Ham\n",
        "        \"HOT DEAL: Get 90% off designer watches! Buy now!\" # Spam\n",
        "    ],\n",
        "    'label': ['ham', 'spam', 'ham', 'spam', 'ham', 'spam', 'ham', 'spam', 'ham', 'spam']\n",
        "}\n",
        "\n",
        "# Convert it into a Pandas DataFrame (a neat table)\n",
        "df = pd.DataFrame(data)\n",
        "\n",
        "# Let's peek at our data!\n",
        "print(\"Here is the data our AI will learn from:\\n\")\n",
        "print(df)"
      ]
    },
    {
      "cell_type": "markdown",
      "source": [
        "**Step 3**: Train-Test Split & Word Vectorization\n",
        "\n",
        "**The Challenge**: Computers don't speak English. They speak Math!\n",
        "The Solution: We use a CountVectorizer to turn our sentences into numbers by counting how often certain words appear (Spam often has words like \"WINNER\", \"Free\", \"Urgent\").\n",
        "Also, we need to hide some data from the AI during training so we can test it later. We call this the Train-Test Split!\n",
        "<br>\n",
        "\n",
        "**Rule of thumb**: Keep atleast 20-30% of the dataset to use for your testing phase."
      ],
      "metadata": {
        "id": "W-11DycRLQ68"
      }
    },
    {
      "cell_type": "code",
      "source": [
        "# 1. Split the data!\n",
        "# X = the text messages, y = the answers (spam/ham)\n",
        "# test_size=0.3 means 30% of data is hidden for testing later.\n",
        "# You will frequently see random_state=42. The number 42 has no special mathematical power; it is simply a popular sci-fi joke from the book The Hitchhiker's Guide to the Galaxy. You can use any integer like 0, 1, or 123 to achieve the exact same effect.\n",
        "X_train, X_test, y_train, y_test = train_test_split(df['text'], df['label'], test_size=0.3, random_state=42)\n",
        "\n",
        "# 2. Initialize the Word Counter (Vectorizer)\n",
        "vectorizer = CountVectorizer()\n",
        "\n",
        "# 3. Translate the training text into a mathematical matrix\n",
        "X_train_math = vectorizer.fit_transform(X_train)\n",
        "\n",
        "# 4. Translate the testing text using the SAME vocabulary\n",
        "X_test_math = vectorizer.transform(X_test)\n",
        "\n",
        "print(\"Words successfully converted to numbers!\")"
      ],
      "metadata": {
        "id": "zoyWD4KqLYgE"
      },
      "execution_count": null,
      "outputs": []
    },
    {
      "cell_type": "markdown",
      "source": [
        "**Step 4**: Train the AI Brain\n",
        "\n",
        "It's time to train! We are using Naive Bayes, a lightning-fast algorithm that relies on probability. It calculates the odds of a message being spam based on the words inside it."
      ],
      "metadata": {
        "id": "BzopCxcrLdT5"
      }
    },
    {
      "cell_type": "code",
      "source": [
        "# Initialize the Naive Bayes AI model\n",
        "ai_classifier = MultinomialNB()\n",
        "\n",
        "# Train the model! The .fit() command is where the actual learning happens.\n",
        "# We give it the math-text (X_train_math) and the answers (y_train).\n",
        "ai_classifier.fit(X_train_math, y_train)\n",
        "\n",
        "print(\"The AI has successfully trained itself!\")"
      ],
      "metadata": {
        "id": "I2wrCeMuLl6I"
      },
      "execution_count": null,
      "outputs": []
    },
    {
      "cell_type": "markdown",
      "source": [
        "**Step 5**: Test and Grade the AI\n",
        "\n",
        "Our AI thinks it's smart now. Let's give it a pop quiz using the 30% of data we hid earlier to see if it actually learned, or if it's just guessing!"
      ],
      "metadata": {
        "id": "9rfrD7uJLsLt"
      }
    },
    {
      "cell_type": "code",
      "source": [
        "# Ask the AI to predict the answers for our hidden test set\n",
        "predictions = ai_classifier.predict(X_test_math)\n",
        "\n",
        "# Grade the test! Compare the AI's predictions to the actual real answers\n",
        "accuracy = accuracy_score(y_test, predictions)\n",
        "\n",
        "print(f\"AI Accuracy Score: {accuracy * 100}%\\n\")\n",
        "\n",
        "print(\"Detailed Report Card:\")\n",
        "print(classification_report(y_test, predictions))"
      ],
      "metadata": {
        "id": "Lc18e1I-Lxpa"
      },
      "execution_count": null,
      "outputs": []
    },
    {
      "cell_type": "markdown",
      "source": [
        "**Step 6**: The Playground (Test Your Own Texts!)\n",
        "\n",
        "Now for the fun part! Let's write our own custom messages and see if our new AI can figure out if we are sending spam or ham. Change the custom_message variable to whatever you want!"
      ],
      "metadata": {
        "id": "S59JQDsLL1QZ"
      }
    },
    {
      "cell_type": "code",
      "source": [
        "def check_spam(message):\n",
        "    # 1. Turn the new message into math\n",
        "    math_message = vectorizer.transform([message])\n",
        "\n",
        "    # 2. Get the AI's prediction\n",
        "    prediction = ai_classifier.predict(math_message)[0]\n",
        "\n",
        "    # 3. Print the result with some flair\n",
        "    if prediction == 'spam':\n",
        "        print(f\"SPAM DETECTED: '{message}'\")\n",
        "    else:\n",
        "        print(f\"SAFE (Ham): '{message}'\")\n"
      ],
      "metadata": {
        "id": "zAjok9kUL7Bs"
      },
      "execution_count": 1,
      "outputs": []
    },
    {
      "cell_type": "markdown",
      "source": [
        "Let's test it out. Put your own Spam Classifier now! *italicized text*"
      ],
      "metadata": {
        "id": "eTJqrazTNEs4"
      }
    },
    {
      "cell_type": "code",
      "source": [
        "# TRY IT YOURSELF!\n",
        "# Change the text inside the quotes to trick the AI!\n",
        "\n",
        "check_spam(\"Hurry, Click here to win an iphone!\")\n",
        "check_spam(\"URGENT: Click the link to claim your free vacation prize!!!\")\n",
        "check_spam(\"Can you review my Python code when you have a second?\")"
      ],
      "metadata": {
        "id": "BpnIwvdANI6y"
      },
      "execution_count": null,
      "outputs": []
    },
    {
      "cell_type": "markdown",
      "source": [
        "*Now use this notebook template to build your own Spam Classifier using your own Spam Mails from your personal dataset.* <br>\n",
        "*Start hacking!*\n",
        "\n"
      ],
      "metadata": {
        "id": "Qp3Owu3LTac8"
      }
    }
  ]
}