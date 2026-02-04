Prototype Development Plan for Mundo Cancel App: Focus on Indalum Windows

Based on the provided catalogs ("Indalum-Catalogo-Linea-Tradicional.pdf" and "Indalum-Catalogo-Linea-Euroalum.pdf"), I've extracted and structured all window types (ventanas) for the prototype. The prototype will prioritize these, as per your instructions, covering traditional and European lines. I'll ignore doors (puertas), facades, and non-window elements unless they directly integrate with windows (e.g., fixed frames or mosquito nets).

The extraction uses the tables of contents, profile diagrams, assembly formulas, dimensions, and performance graphs from the PDFs. Each window type includes:
	•	Key Profiles: Codes, descriptions, and dimensions (in inches/mm where specified).
	•	Assembly Formulas: Cutting formulas (e.g., for height H, width V) and quantities.
	•	Compatibility: Combinations with other elements (e.g., mosquito nets, double glass).
	•	Performance Data: Optimal dimensions from graphs (e.g., max height vs. width under wind pressure).
	•	Implementation Suggestions: How to model in the app using the provided stack (e.g., Three.js for 3D, Zustand for state, GPT for suggestions).

This data can be stored in a PostgreSQL database as JSON objects for profiles, with vector embeddings in Pinecone for AI searches. The editor will use react-three-fiber to render profiles as 3D extrusions based on these dimensions. Offline sync via Replicache will allow field use.
