# AI Shift Scheduler: NLP to OR-Tools

An intelligent web application that takes plain-text scheduling requirements and automatically generates an optimal, constraint-based shift schedule. 

By combining the natural language understanding of Large Language Models (LLMs) with the mathematical rigor of Constraint Programming (CP), this tool allows managers to simply *describe* their needs instead of manually coding complex scheduling rules.

---

## Architecture: How It Works

The application operates on a smart, two-stage pipeline:

**1. The LLM (Google Gemini) handles comprehension (NLP)**
The user writes the scheduling problem in their own words. The application sends this text to the Gemini API (`client.models.generate_content`), prompting it to act as a structured "translator." Gemini reads the text, identifies the employees, days, and specific rules, and extracts everything into a strict, validated **JSON** file.

**2. Google OR-Tools handles the solving (Optimization)**
Next, the code passes this JSON to the `solve_with_ortools()` function. OR-Tools (a mathematical constraint solver) doesn't understand plain language, but it perfectly understands the structured JSON variables. It mathematically defines the variables, sets up the equations (e.g., maximum shifts per week, required rest periods), applies the individual employee constraints, and calculates the optimal, fair schedule.

**In short:** 
The LLM acts as the **communication bridge** between the human and the machine (handling the NLP), while OR-Tools acts as the **optimization brain** that actually solves the puzzle.

---

## Features

* **Natural Language Input:** No need to fill out complex forms or write code. Just describe your team and their constraints.
* **Smart Constraint Parsing:** Automatically detects individual time-off requests, shift capacities, and fatigue rules (e.g., no morning shift right after a night shift).
* **Guaranteed Fairness:** Calculates and displays a statistical breakdown of shifts per employee (Morning, Afternoon, Night, and Total) to ensure equitable workload distribution.
* **HTML Table Export:** Outputs clean, readable schedules and statistics directly in the browser via Pandas and Flask.

---

## Quick Demo

Want to see the app in action? Copy and paste the following prompt directly into the application's input field to test it out:

> I have 10 employees: George, Mary, Nicolas, James, Matthew, Olivia, Charlotte, Mark, Sophia, and Evelyn. I need a 7-day schedule with 3 shifts per day: morning, afternoon, and night. Each shift must have exactly 2 employees. Please apply the following constraints. George cannot work the Monday afternoon shift. Mary cannot work at all on Thursday. Evelyn cannot work the Sunday morning shift.

The app will instantly parse this request, map it to the mathematical solver, and generate a complete 7-day schedule along with a fairness statistics table!

---

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/yourusername/ai-shift-scheduler.git](https://github.com/yourusername/ai-shift-scheduler.git)
   cd ai-shift-scheduler
   ```

2. **Install the dependencies**
   Make sure you have Python installed, then run:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up your Environment Variables**
   Create a `.env` file in the root directory and add your Google Gemini API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

4. **Run the Application**
   ```bash
   python app.py
   ```
   Open your browser and navigate to `http://localhost:5000`.