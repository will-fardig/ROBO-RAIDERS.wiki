This is the preliminary tech stack for the Robo Raiders project made with Unity.

## Unity Client
- Engine Framework: Unity 6 (v6000.5.10f1)
- Programming Language: primarily C#
- Input Management: Unity's in-built Input System
- Game State Management: Unity Scripts
- UI Feedback: Unity's UI Toolkit

## AI Model
- Host: Unity Sentis (it can run AI models inside Unity)
- Format: ONNX (.onnx is the standard file type for this)
- Tailoring: pre-trained model is the current intent

## Data Collection
- Local Storage: saving games using SQLite and JSON
- AI Data: offloaded after game is closed; unique for each run

## DevOps
- Version Control: using Git to track all changes
- Repository: hosted on GitHub