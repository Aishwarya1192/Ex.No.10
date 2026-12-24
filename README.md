# Ex.No.10
Content Creation (Reports, Articles, Case Studies, etc.) Using Prompt Patterns

## Reg. No. 212225060005

# Aim:
To develop an AI-based Circuit Design Assistant using Prompt Engineering techniques in the Electronics and Communication Engineering (ECE) domain. The objective is to demonstrate how effective prompt design, prompt iteration, AI output evaluation, and ethical considerations can be used to solve engineering problems, generate circuit design suggestions, perform basic calculations, and improve the quality, accuracy, and relevance of AI-generated outputs using ChatGPT or similar models.

# Procedure
## 1. Selection of Engineering DomainSelect one engineering domain for developing a Prompt Engineering solution.
Examples:
1. Civil Engineering
2. Mechanical Engineering
3. Artificial Intelligence
4. Robotics
5. Agriculture
6. Healthcare
7. Manufacturing
8. Environmental Monitoring
Selected Domain: Electronics and Communication Engineering (ECE).

## 2. Problem Identification
Identify a real-world problem in the selected engineering domain. In electronics, students often face difficulties in understanding circuit operation, selecting suitable components, performing circuit calculations, and troubleshooting electronic circuits.

## 3. Introduction to Prompt Engineering
Understand the following prompting techniques:

* Query Decomposition: Breaking complex engineering problems into smaller steps, such as identifying components, calculating values, and explaining circuit operation.
* Decision Making: Asking the AI model to select suitable components or design approaches based on given requirements.
* Answer Engineering: Providing specific instructions about how the AI should organize its response, including formulas, calculations, tables, and explanations.
* Fact Check List: Verifying circuit calculations, component specifications, and technical information.
* Tail Generation: Extending the AI response with additional explanations, applications, advantages, and limitations.
* Menu Actions: Providing multiple options, such as circuit explanation, component selection, calculation, and troubleshooting.
* Semantic Filter: Controlling the language, technical depth, and presentation style according to the target audience

## 4. Designing the AI Solution
Develop an AI Circuit Design Assistant using ChatGPT. The system accepts electronic circuit requirements from users and generates:

* Circuit explanations
* Component recommendations
* Basic electrical calculations
* Circuit design suggestions
* Troubleshooting guidance

## 5. Creating the Prompts
* Begin with simple prompts to generate basic circuit explanations.
* Add component values and technical requirements.
* Apply advanced prompting techniques to improve the responses.
* Refine the prompts by specifying the output format and calculation steps.

## 6. Prompt Iteration
Generate an initial response and gradually improve the prompt by adding more details, constraints, and instructions:
* Iteration 1: Basic circuit explanation.
* Iteration 2: Add component values and calculations.
* Iteration 3: Specify the output structure and explanation style.
* Iteration 4: Verify calculations and technical accuracy.

## 7. AI Output Evaluation
Evaluate the generated responses based on:
* Accuracy: Whether the calculations and technical information are correct.
* Relevance: Whether the response addresses the engineering problem.
* Clarity: Whether the explanation is understandable.
* Completeness: Whether all required information is provided.
* Consistency: Whether the component values and explanations remain consistent.

## 8. Ethical Considerations
Consider responsible AI usage by verifying technical information, protecting user privacy, avoiding misleading recommendations, and ensuring that circuit designs meet appropriate safety requirements.

# Selected Engineering Project: Automatic Room Light Using LDR Sensor

## Problem Statement
Manual room light switches often waste electricity when lights are accidentally left ON in daylight. Students building a simple automated solution frequently face difficulties in selecting the right components, calculating the LDR voltage divider output, and troubleshooting wiring faults. The proposed AI Smart Room Light Assistant helps students by providing clear circuit explanations, component suggestions, basic calculations, and troubleshooting guidance through structured prompts.

## Proposed Solution
The proposed solution uses ChatGPT as an AI-based electronics assistant. Users enter their automatic lighting requirements, and the AI generates suitable explanations, voltage divider calculations, and component recommendation.

## Working Process
* User enters the automatic room light requirement.
* AI identifies the circuit type (LDR voltage divider + transistor switch + LED).
* AI suggests suitable electronic components.
* AI performs the required voltage divider calculations.
* AI generates circuit explanations and design suggestions.
* The output is evaluated and improved through prompt iteration.

## Prompt Design
Prompt design is the process of preparing effective instructions to guide the AI model and obtain accurate and relevant responses.

### Prompt 1 – Basic Prompt
Input Prompt:
```
"Explain how an automatic room light works using an LDR sensor."
```
AI Output:
An automatic room light uses an LDR (Light Dependent Resistor) whose resistance changes with light intensity. In bright light, its resistance is low, keeping the light OFF. In darkness, its resistance increases, triggering the circuit to turn the light ON automatically.

### Prompt 2 – Detailed Prompt
Input Prompt:
```
"Act as an electronics tutor. Explain how to design a simple dark-activated LED circuit using a 5V DC supply, an LDR sensor, and a 10kΩ fixed resistor in a voltage divider. Calculate the output voltage when the LDR resistance is 10kΩ in dim light and explain the circuit operation step by step."
```
AI Output:
Given:
* Input Supply Voltage (V_in) = 5V
* Fixed Resistor (R_1) = 10kΩ
* LDR Resistance in dim light (R_LDR) = 10kΩ

### Voltage divider calculation:
<img width="380" height="232" alt="image" src="https://github.com/user-attachments/assets/caccccf9-ed2f-426b-9215-8938d39c548c" />

As the room gets darker, R_LDR increases further, raising V_out toward 5V. This higher voltage is fed to the base of a switching transistor (such as a BC547), which turns ON the LED.

### Prompt 3 – Component Selection Prompt
Input Prompt:
```
"Suggest suitable electronic components for a basic automatic room light circuit using an LDR. Explain the function of each component and present the information in a table."
```
AI Output:
| Component |	Function |
| :--- | :---: |
| 5V Battery / USB Supply	| Provides safe low-voltage DC power |
| LDR Sensor | Detects surrounding light intensity |
| 10kΩ Resistor	| Forms a voltage divider with the LDR |
| NPN Transistor (e.g., BC547) | Acts as an electronic switch |
| LED & Current-Limiting Resistor |	Emits light safely without overcurrent |
| Breadboard & Jumper Wires |	Used to assemble and connect the circuit |

### Prompt 4 – Troubleshooting Prompt
Input Prompt:
```
"Act as an electronics troubleshooting assistant. Explain possible reasons why an automatic LDR room light circuit is not working properly. Present the causes and solutions in a table."
```
AI Output:
| Problem | Possible Solution |
| :--- | :---: |
| Light stays ON constantly | Cover/test the LDR or verify the 10kΩ resistor value | 
| Light never turns ON | Check LED and transistor pin polarity | 
| Loose breadboard connection | Re-seat jumper wires and component leads | 
| No power supply | Check the 5V battery/USB voltage with a multimeter |

### Prompt Iteration
Prompt iteration means improving the initial prompt by adding more specific instructions and requirements.

### Iteration 1 – General Instruction
* Prompt: "Explain an automatic room light."
* Result: The AI provides a basic overview of an automatic light.
* Limitation: The response does not include component specifications or calculations.

### Iteration 2 – Adding Specific Requirements
* Prompt: "Explain an automatic room light using a 5V supply, an LDR, and a 10kΩ resistor. Calculate the output voltage when R_LDR = 10kΩ."
* Result: The AI provides the voltage divider calculation (2.5V) and component details.
* Improvement: The response becomes more specific and useful.

### Iteration 3 – Adding Output Structure
* Prompt: "Explain the LDR automatic room light with its aim, components table, circuit operation, voltage divider calculation, applications, and conclusion. Use simple language suitable for ECE students."
* Result: The AI generates a structured explanation with separate sections.
* Improvement: The response becomes easier to understand and suitable for academic documentation.

### Iteration 4 – Accuracy Verification
* Prompt: "Verify the voltage divider calculation for both bright light R_LDR = 1kΩ and dark room R_LDR = 100kΩ conditions. Check the units and mention any assumptions."
* Result: The AI reviews both test cases and confirms the light turns OFF in bright light and ON in darkness.
* Improvement: The final response becomes more reliable and technically accurate.

## Test Case Scenarios for Engineering Applications (Any 2)

### Test Case 1 – Bright Light Condition
User Input:
```
"Calculate the output voltage of the LDR voltage divider V_in = 5V, R_1 = 10kΩ in a bright room where R_LDR = 1kΩ."
```


AI OUTPUT:

<img width="650" height="487" alt="image" src="https://github.com/user-attachments/assets/ab384445-eea1-43a6-b64c-38d85ecb31dd" />

Result:
The AI correctly calculates the output voltage as 0.45V (too low to trigger the transistor), keeping the room light OFF.

### Test Case 2 – Dark Room Condition
User Input:
```
"Calculate the output voltage of the same LDR voltage divider V_in = 5V, R_1 = 10kΩ in a dark room where R_LDR = 100kΩ."
```


AI OUTPUT:

<img width="668" height="486" alt="image" src="https://github.com/user-attachments/assets/883bd233-12e3-4c24-badf-ee0fdbce9cec" />

Result:
The AI correctly calculates the output voltage as 4.55V (high enough to turn the transistor ON), switching the room light ON.

### AI Output Evaluation
AI-generated responses are evaluated using the following parameters:

* Accuracy: Check whether the voltage divider calculations and component information are correct
* Relevance: Verify whether the response addresses the automatic lighting requirement.
* Clarity: Ensure that the explanation is easy to understand.
* Completeness: Check whether all requested sections are included.
* Consistency: Verify that the component values and calculations remain consistent throughout the response.

### Ethical Considerations
Ethical considerations are important when using AI for engineering applications:

1. Accuracy: AI-generated circuit calculations must be verified before practical implementation.
2. Safety: Circuit suggestions must consider voltage, current, and power ratings—beginners should stay on safe low-voltage DC instead of connecting AC mains directly to a breadboard.
3. Privacy: Personal information and confidential project details should not be entered unnecessarily.
4. Bias: Component recommendations should be evaluated objectively.
5. Transparency: Users should understand that AI-generated suggestions may contain errors.
6. Human Verification: Final circuit designs must be reviewed and tested by qualified individuals before practical use.

### Applications
1. Energy-saving automatic room lighting.
2. Night lamps and hallway/corridor lighting.
3. Automatic street lights and garden lights.
4. Beginner ECE electronics and breadboard labs.
5. Student mini-project development.
6. Self-learning embedded and sensor fundamentals.

### Advantages
1. Provides quick, clear explanations of sensor-based circuits.
2. Uses low-cost, easily available components.
3. Reduces the time required to find basic circuit information.
4. Provides step-by-step voltage divider calculations.
5. Supports interactive learning and quick troubleshooting.

### Limitations and Future Scope
#### Limitations:
1. AI may generate incorrect technical information or pinouts.
2. It cannot replace physical breadboard and multimeter testing.
3. Generated suggestions require human verification.

#### Future Scope:
1. Adding a PIR motion sensor so lights only turn ON when someone is in the room.
2. Integrating a relay module (with proper safety isolation) to control full-size room bulbs.
3. Pairing with a microcontroller (such as an ESP32) for app-based monitoring.
4. Integration with circuit simulation software and automatic diagram generation.

# Deliverables
1. Complete Project Report: Documentation of the problem, solution, prompt design, evaluation, and ethical considerations.
2. Prompt Repository: Collection of basic, detailed, and refined prompts.
3. Presentation: Slides explaining the project objectives, working process, and results.
4. Demonstration: Live demonstration of the AI Smart Room Light Assistant using ChatGPT.

# Conclusion
By applying various Prompt Engineering techniques, an AI Smart Automatic Room Light Assistant can be developed to support electronics students in understanding LDR sensor circuits, selecting components, performing basic voltage divider calculations, and troubleshooting faults. This experiment demonstrates how prompt design, prompt iteration, and output evaluation improve the quality, clarity, and relevance of AI-generated engineering solutions, while highlighting the importance of ethical AI usage and human verification.
