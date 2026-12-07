# Ex.No.6 AI-Assisted Programming and Debugging

# Aim: 
Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

## AI TOOLS REQUIRED

- ChatGPT
- Google Gemini
- Microsoft Copilot
- Python
- C Compiler
- Java Compiler / JDK

## 1. EXPLANATION

AI-assisted programming uses artificial intelligence tools to support software development. AI tools can generate source code from natural-language prompts, identify programming errors, suggest optimized solutions, explain algorithms, calculate time and space complexity, and generate unit test cases.

In this experiment, a common engineering application related to electric vehicle technology is selected. The same problem is provided to multiple AI tools using a programmer persona. The generated programs are analyzed, tested, debugged, and compared.

The experiment also evaluates how AI assistance improves coding speed, code readability, debugging efficiency, and software development productivity compared to manual programming.

## 2. APPLICATION SELECTED

**Application Title: EV Battery Monitoring and Temperature Alert System**

### Problem Statement

Electric vehicle batteries must be monitored continuously to ensure safe operating conditions. Excessive battery temperature or low battery voltage may affect performance, battery life, and safety.

The objective is to develop a simple program that accepts battery voltage, temperature, and state of charge (SOC), evaluates the input values, and generates suitable warnings based on predefined thresholds.

### Requirements

- Accept battery voltage, temperature, and SOC values.
- Validate the input values.
- Detect low battery voltage.
- Detect excessive battery temperature.
- Detect low state of charge.
- Generate a battery status report.
- Provide clear warning messages.

**Demonstration thresholds used in this program:**

- Voltage below 300 V → Low voltage warning
- Temperature above 45°C → High temperature warning
- SOC below 20% → Low battery warning

*These are illustrative thresholds for a software demonstration and not universal EV battery safety limits.*

## 3. PERSONA PROMPT

The following prompt is used with multiple AI tools.

### Prompt

> Act as an experienced software programmer and embedded systems engineer specializing in electric vehicles, battery monitoring, Python, C, and Java.
>
> Develop a simple EV Battery Monitoring and Alert System that accepts battery voltage, temperature, and state of charge (SOC) as inputs.
>
> The program must:
>
> 1. Validate the input values.
> 2. Detect low battery voltage below 300 V.
> 3. Detect high battery temperature above 45°C.
> 4. Detect low SOC below 20%.
> 5. Display warnings for abnormal values.
> 6. Display a normal status if no warning conditions are detected.
>
> Generate the program in Python, C, and Java.
>
> After generating the code:
> - Identify possible bugs.
> - Debug and improve the program.
> - Optimize the code where possible.
> - Explain the time and space complexity.
> - Generate test cases for normal and abnormal inputs.
> - Explain the program in a simple manner.
> - Compare the generated solutions and discuss their advantages and limitations.
>
> Ensure the code is readable, beginner-friendly, and suitable for a college engineering project demonstration.

## 4. PYTHON IMPLEMENTATION

```python
def monitor_battery(voltage, temperature, soc):
    if voltage <= 0 or temperature < -50 or soc < 0 or soc > 100:
        return ["Invalid input"]

    alerts = []

    if voltage < 300:
        alerts.append("Low voltage warning")

    if temperature > 45:
        alerts.append("High temperature warning")

    if soc < 20:
        alerts.append("Low battery warning")

    if not alerts:
        alerts.append("Battery operating normally")

    return alerts


# Example usage
voltage = 350
temperature = 40
soc = 75

result = monitor_battery(voltage, temperature, soc)

for message in result:
    print(message)
```

### Output

```text
Battery operating normally
```

## 5. C IMPLEMENTATION

```c
#include <stdio.h>

void monitorBattery(float voltage, float temperature, float soc)
{
    if (voltage <= 0 || temperature < -50 || soc < 0 || soc > 100)
    {
        printf("Invalid input\n");
        return;
    }

    int warning = 0;

    if (voltage < 300)
    {
        printf("Low voltage warning\n");
        warning = 1;
    }

    if (temperature > 45)
    {
        printf("High temperature warning\n");
        warning = 1;
    }

    if (soc < 20)
    {
        printf("Low battery warning\n");
        warning = 1;
    }

    if (!warning)
    {
        printf("Battery operating normally\n");
    }
}

int main()
{
    float voltage = 350;
    float temperature = 40;
    float soc = 75;

    monitorBattery(voltage, temperature, soc);

    return 0;
}
```

### Output

```text
Battery operating normally
```

## 6. JAVA IMPLEMENTATION

```java
public class EVBatteryMonitor {

    static void monitorBattery(double voltage,
                              double temperature,
                              double soc) {

        if (voltage <= 0 || temperature < -50 ||
            soc < 0 || soc > 100) {
            System.out.println("Invalid input");
            return;
        }

        boolean warning = false;

        if (voltage < 300) {
            System.out.println("Low voltage warning");
            warning = true;
        }

        if (temperature > 45) {
            System.out.println("High temperature warning");
            warning = true;
        }

        if (soc < 20) {
            System.out.println("Low battery warning");
            warning = true;
        }

        if (!warning) {
            System.out.println("Battery operating normally");
        }
    }

    public static void main(String[] args) {
        double voltage = 350;
        double temperature = 40;
        double soc = 75;

        monitorBattery(voltage, temperature, soc);
    }
}
```

### Output

```text
Battery operating normally
```

## 7. BUG IDENTIFICATION AND DEBUGGING

The following potential bugs and limitations were examined:

| Bug / Issue | Description | Solution |
|---|---|---|
| Invalid voltage | Negative or zero voltage may be accepted without validation | Check voltage before processing |
| Invalid SOC | SOC values may exceed 100% or fall below 0% | Add range validation |
| Temperature range | Unrealistic temperature input may produce misleading alerts | Validate the lower temperature boundary |
| Missing warning | Program may not display any message when all values are normal | Add a normal-status message |
| Multiple faults | Program may detect only one fault if using `elif` | Use independent `if` statements to detect multiple faults |
| Input type | Non-numeric input may cause conversion errors | Validate input type in interactive versions |

### Debugging Improvement

Using independent `if` statements instead of `if-elif` allows the program to detect multiple abnormal conditions at the same time.

For example, if battery temperature is high and SOC is low, the program can display both warnings instead of only one.

## 8. CODE OPTIMIZATION

The program was improved by:

- Using a separate function for battery monitoring.
- Avoiding repeated code.
- Using early return for invalid inputs.
- Using a Boolean variable to track warning conditions in C and Java.
- Using a list to collect multiple alerts in Python.
- Keeping the logic simple and readable.

Since the program contains only three condition checks, advanced optimization is unnecessary. Readability and correctness are more important than reducing a few operations.

## 9. TIME AND SPACE COMPLEXITY

The program performs a fixed number of validation and threshold checks.

| Language | Time Complexity | Space Complexity |
|---|---|---|
| Python | O(1) | O(1) |
| C | O(1) | O(1) |
| Java | O(1) | O(1) |

### Explanation

**Time Complexity – O(1):** The program checks a fixed number of conditions regardless of the size of the input. Therefore, the execution time remains constant.

**Space Complexity – O(1):** The program stores only a fixed number of input values, Boolean variables, and a small fixed set of alert messages. The memory usage does not grow with input size.

## 10. UNIT TESTING

| Test Case | Voltage (V) | Temperature (°C) | SOC (%) | Expected Output |
|---|---:|---:|---:|---|
| TC01 | 350 | 40 | 75 | Battery operating normally |
| TC02 | 250 | 35 | 70 | Low voltage warning |
| TC03 | 350 | 50 | 70 | High temperature warning |
| TC04 | 350 | 35 | 15 | Low battery warning |
| TC05 | 250 | 50 | 15 | All three warnings |
| TC06 | -10 | 35 | 70 | Invalid input |
| TC07 | 350 | 35 | 120 | Invalid input |
| TC08 | 350 | -60 | 70 | Invalid input |

### Python Unit Testing

```python
import unittest

def monitor_battery(voltage, temperature, soc):
    if voltage <= 0 or temperature < -50 or soc < 0 or soc > 100:
        return ["Invalid input"]

    alerts = []

    if voltage < 300:
        alerts.append("Low voltage warning")

    if temperature > 45:
        alerts.append("High temperature warning")

    if soc < 20:
        alerts.append("Low battery warning")

    if not alerts:
        alerts.append("Battery operating normally")

    return alerts


class TestBatteryMonitor(unittest.TestCase):

    def test_normal(self):
        self.assertEqual(
            monitor_battery(350, 40, 75),
            ["Battery operating normally"]
        )

    def test_low_voltage(self):
        self.assertIn(
            "Low voltage warning",
            monitor_battery(250, 35, 70)
        )

    def test_high_temperature(self):
        self.assertIn(
            "High temperature warning",
            monitor_battery(350, 50, 70)
        )

    def test_low_soc(self):
        self.assertIn(
            "Low battery warning",
            monitor_battery(350, 35, 15)
        )

    def test_invalid_soc(self):
        self.assertEqual(
            monitor_battery(350, 35, 120),
            ["Invalid input"]
        )


if __name__ == "__main__":
    unittest.main()
```

### Expected Testing Result

All five unit tests should pass if the implementation behaves according to the specified requirements.

## 11. COMPARISON OF AI TOOLS

| AI Tool | Code Generation | Debugging | Explanation | Observation |
|---|---|---|---|---|
| ChatGPT | Generates code in multiple languages | Identifies errors and suggests fixes | Detailed step-by-step explanations | Useful for structured coding and debugging |
| Gemini | Generates alternative implementations | Suggests improvements and corrections | Explains logic and code behavior | Useful for comparing alternative solutions |
| Copilot | Provides code suggestions and completions | Assists with fixing errors during development | Explains code and suggests refactoring | Useful for IDE-based coding assistance |

*The table represents general capabilities. Actual results and ratings should be recorded after testing the same prompt in each tool.*

## 12. AI-ASSISTED PROGRAMMING VS MANUAL PROGRAMMING

| Factor | Manual Programming | AI-Assisted Programming |
|---|---|---|
| Code generation | Programmer writes code from scratch | AI generates code from prompts |
| Development time | Usually takes longer | Can reduce initial coding time |
| Debugging | Errors found through manual inspection and testing | AI can identify potential errors and suggest fixes |
| Learning | Requires understanding syntax and logic through practice | Provides explanations and examples |
| Optimization | Programmer analyzes and improves code | AI suggests alternative approaches |
| Accuracy | Depends on programmer knowledge and testing | Depends on prompt quality and verification |
| Reliability | Achieved through testing and validation | Generated code must also be tested and validated |
| Creativity | Programmer develops their own approach | AI can provide alternative ideas and approaches |

## 13. CODE QUALITY ANALYSIS

| Criterion | Observation |
|---|---|
| Readability | Code is simple and easy to understand |
| Modularity | Battery monitoring is separated into a function |
| Maintainability | Thresholds can be modified easily |
| Error handling | Invalid inputs are checked |
| Efficiency | Uses constant-time condition checks |
| Portability | The logic can be implemented in Python, C, and Java |
| Reliability | Requires further testing for real battery systems |

## 14. ANALYSIS AND OBSERVATIONS

AI tools successfully generated the battery monitoring program in Python, C, and Java. The generated code followed the same logic across all three languages.

The program demonstrated input validation, threshold checking, fault detection, and warning generation. AI assistance also helped identify possible bugs, explain the logic, analyze complexity, and generate unit tests.

AI-assisted programming reduced the effort required to write repetitive code and made it easier to understand unfamiliar programming syntax. However, the generated programs still required review and testing to ensure correctness.

For an actual EV battery management system, this simple program would require additional features such as sensor integration, calibrated thresholds, fault handling, data logging, communication interfaces, and safety mechanisms.

## 15. CONCLUSION

AI-assisted programming provides an effective method for generating, debugging, optimizing, and testing software. By using AI tools with a programmer persona, the EV battery monitoring application was implemented in Python, C, and Java.

The experiment showed that AI can reduce development time, assist in debugging, improve code understanding, and generate unit test cases. However, manual review, testing, and engineering validation remain essential to ensure reliable and safe software.

# Result: 
The corresponding Prompt is executed successfully.
