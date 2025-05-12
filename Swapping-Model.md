After opening the unity project and the main scene at `Assets/Scenes/MainScene`, the model that is rendered can be swapped out.

 1. Find a desired model, and export it as FBX to the `Assets/Models` folder:

![Pasted image 20250512145206](https://github.com/user-attachments/assets/b3053e84-20e3-4c92-bcb2-d75605b3f2e7)
![Pasted image 20250512145256](https://github.com/user-attachments/assets/3a96d04d-d2ae-430f-afbc-8d2cf4c65cea)
 2. Make sure to enable `Read/Write` in the `Model` tab:

![Pasted image 20250512145351](https://github.com/user-attachments/assets/3b18a193-83d4-4015-9e21-0e6fad877f98)

 3. Add the new model as a child under the `Model` game object, and disable the old models:

![Pasted image 20250512145439](https://github.com/user-attachments/assets/d68ccb13-e122-4b65-822d-b2a1d0a86a2c)

 4. Create a new material using the `NeuroViz` shader, and drag it to the model to assign it:

![Pasted image 20250512145633](https://github.com/user-attachments/assets/c004fcb6-caa1-43e9-adfa-bab77c36656e)

 5. Add a `Outline` component to the meshes that should glow, and assign it in the `Update Parameters` component:

![Pasted image 20250512145726](https://github.com/user-attachments/assets/7a772f7d-3d0b-410a-9ce4-84bae27e6ead)
![Pasted image 20250512145743](https://github.com/user-attachments/assets/eec52a98-e2be-4179-b926-96c8213b12d3)

 6. The model should now be integrated with the rest of the application, you can try modifying parameters:

![Pasted image 20250512150108](https://github.com/user-attachments/assets/57e9b198-d57d-490a-ab63-1171e7a3f1eb)
