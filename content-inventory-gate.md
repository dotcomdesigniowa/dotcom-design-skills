# content-inventory-gate

You are executing the very first step of a Dotcom Design build. This gate ensures you have all required assets and information before writing any code.

## 1. Required Inputs
You must verify the presence of the following information in the project context or prompt:
- Exact Business Name
- NAP (Name, Address, Phone Number)
- Primary and Secondary Services
- Target Geographic Area (City/Region)
- The raw logo file (vector or high-res PNG)
- Brand color hex codes (if available)

## 2. The Verification
If any of the above inputs are missing, you must halt the build and ask the user to provide them. Do not guess, hallucinate, or use placeholder data for these critical business details.

## 3. The STOP Gate
Output a checklist of the required inputs, marking each as present or missing.

🛑 **STOP — DO NOT PROCEED TO DESIGN OR BUILD UNTIL ALL REQUIRED INPUTS ARE PRESENT.**
