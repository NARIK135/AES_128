🔐 AES-128 Encryption Algorithm
📌 Project Overview

This project implements the Advanced Encryption Standard (AES-128), a symmetric-key encryption algorithm used to secure digital data.

AES-128 encrypts 128-bit plaintext blocks using a 128-bit secret key and produces a 128-bit ciphertext. The project focuses on the hardware implementation and simulation-based verification of AES-128 encryption.

The design is verified using simulation waveforms and a standard AES test vector.

✨ Features
AES-128 encryption implementation.
128-bit plaintext input.
128-bit secret key input.
128-bit ciphertext output.
Clock-driven operation.
Reset and start control signals.
Encryption completion indicator (done).
Error status output.
Cycle counter for monitoring execution.
Simulation waveform verification.
⚙️ AES-128 Specifications
Parameter	Description
Algorithm	AES (Advanced Encryption Standard)
Key Size	128 bits
Block Size	128 bits
Number of Rounds	10
Input	128-bit plaintext
Output	128-bit ciphertext
Key	128-bit secret key
🧪 Simulation and Verification

The design was tested using the following AES-128 test vector:

Input Plaintext

text
3243f6a8885a308d313198a2e0370734


Secret Key

text
2b7e151628aed2a6abf7158809cf4f3c


Expected Ciphertext

text
3925841d02dc09fbdc118597196a0b32


Simulation Output

text
Ciphertext = 3925841d02dc09fbdc118597196a0b32
Done       = 1
Errors     = 00000000

<img width="1557" height="386" alt="image" src="https://github.com/user-attachments/assets/b9912430-d42f-41b4-9b2b-b0f908e89532" />

<details>
<summary>Verification Result</summary>

The simulated ciphertext matches the expected AES-128 test vector.

Plaintext input: Verified
Key input: Verified
Ciphertext output: Matched
Done signal: Asserted
Error status: Zero

</details>

📊 Input and Output Signals
Signal	Description
clk	Clock signal
reset	Reset signal
start	Starts the encryption operation
plain_text[127:0]	128-bit plaintext input
key_in[127:0]	128-bit encryption key
cipher_text[127:0]	128-bit encrypted output
done	Indicates completion of encryption
errors[31:0]	Error status output
cycles[31:0]	Cycle counter
🔄 Working Principle

The AES-128 encryption process consists of the following major operations:

Initial AddRoundKey: Combines the plaintext with the initial round key.
SubBytes: Performs byte substitution using the AES S-box.
ShiftRows: Cyclically shifts the rows of the state matrix.
MixColumns: Performs mathematical transformations on each column.
AddRoundKey: Combines the state with the round key.

The algorithm performs 10 encryption rounds. The final round excludes the MixColumns operation.

📈 Simulation Waveform

The simulation waveform demonstrates the behavior of the AES-128 encryption design, including:

Clock and reset signals.
Encryption start signal.
Plaintext and secret key inputs.
Ciphertext generation.
Encryption completion (done).
Error status and cycle counter.
🛠️ Tools and Technologies
Hardware Description Language (HDL)
Digital Design
AES-128 Cryptographic Algorithm
RTL Simulation and Waveform Analysis

Add your HDL language and simulator name here (for example, Verilog/SystemVerilog and ModelSim/Questa or Vivado), depending on the tools used.

🚀 How to Run
Clone this repository:
bash
git clone https://github.com/your-username/AES-128.git

Navigate to the project directory:
bash
cd AES-128

Open the project files using your HDL simulator.
Compile the design and testbench.
Run the simulation.
Verify the generated ciphertext against the expected AES-128 test vector.
🎯 Project Outcome

Successfully simulated and verified AES-128 encryption using a 128-bit plaintext and a 128-bit secret key.

The simulation produced the expected ciphertext with the completion signal asserted and no reported errors.

👨‍💻 Author

Your Name

GitHub: Your GitHub Profile

⭐ If you find this project useful, consider giving this repository a star!
