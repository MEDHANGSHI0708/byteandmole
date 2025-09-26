Organic Chemistry Reaction Prediction – Advanced Features & UI

The dataset provides >900,000 organic reaction examples (reactant SMILES → product SMILES) – a scale even larger than the well-known USPTO patent set (~479k reactions)
arxiv.org
. SMILES (a line notation for molecules
en.wikipedia.org
) are used as input, which our system converts back to 2D/3D structures for display. For example, the 2D skeletal formula of caffeine (shown below) corresponds to a SMILES string like CN1C=NC2=C1C(=O)N(C(=O)N2C)C
en.wikipedia.org
. An interactive molecule sketcher (e.g. Ketcher or RDKit.js) can let users draw reactants or products, automatically generating SMILES to feed the model. Figure: A SMILES string encodes molecular structure (e.g. caffeine). Our UI will display such structures graphically
en.wikipedia.org
.


ML Tasks and Novel Features

We can leverage this rich dataset for many advanced tasks:

Forward Reaction Prediction: Train a seq2seq/Transformer model (treating SMILES as text) to predict products from given reactants. State-of-the-art models like ReactionT5 (pre-trained on large reaction corpora) reach 97.5% top-1 accuracy for product prediction
researchgate.net
. We would implement a fine-tuned transformer or Graph Neural Network (GNN) to achieve similar performance on this dataset.

Retrosynthesis (Backward Prediction): Reverse the problem – given a product SMILES, predict possible reactants. ReactionT5 also tackled this with 71.0% accuracy
researchgate.net
. We can build a complementary model to suggest synthetic routes or alternative reactants for a target molecule.

Yield/Performance Regression: If yield or performance metrics are available (some reactions may include yields mined from text), we can train regression models to predict reaction yield or conversion. Precedents include ReactionT5 (achieving R²≈0.947
researchgate.net
) and graph-based models like GraphRXN (R²≈0.712
researchgate.net
 on high-throughput data). This lets us forecast how “successful” a reaction is under typical conditions.

Reaction Classification and Clustering: Without explicit labels, we can cluster reactions by learned embedding. ReactionT5 authors show that UMAP on hidden vectors naturally groups reactions by type or conditions
researchgate.net
. We can train a classifier or use unsupervised learning to categorize reactions (e.g. by mechanism or functional group changes). A “Reaction Explorer” UI can display a 2D map of reaction clusters, letting judges see how our model has learned the structure of reaction space.

Atom-Mapping (Highlighting Changes): Use attention or graph methods to identify exactly which bonds/atoms change. The RXNMapper approach shows that a Transformer’s attention weights can unsupervisedly infer atom rearrangements
researchgate.net
. We can integrate this to highlight, in the UI, the reaction center: color-coded bonds that break/form. This makes the model’s prediction transparent and educative.

Physically Constrained Prediction (Electron Flow): Embed chemical constraints to avoid unphysical answers. For instance, the FlowER method represents reactions via an electron-flow (bond-electron) matrix and enforces exact conservation of atoms/electrons
nature.com
. Integrating such a constraint means our model never “hallucinates” extra atoms. We could use a simplified version (e.g. check mass balance of predicted SMILES) or even adopt a flow-matching layer as in FlowER to ensure predictions obey fundamental chemistry
nature.com
.

Reaction Generation & Novelty: Beyond single-step prediction, we can generatively propose novel reactions or multi-step pathways. For example, using a fine-tuned language model to suggest plausible new products from given inputs, or chaining predicted reactions into synthetic routes. This could be showcased by letting the user input a starting molecule and exploring multiple “next-step” products. Because foundation models (like ReactionT5) capture general chemistry patterns
researchgate.net
, our system could even suggest creative or unusual reactions, impressing judges with AI-driven discovery.

Search and Recommendation: Implement a similarity-search feature: given any reactant/product SMILES (or drawn structure), find the closest matches in the dataset. We can index SMILES fingerprints or embeddings and build a “reaction retrieval” tool. For example, a chemist could draw a partial structure and see known reactions that involve it. This demonstrates practical utility (like a mini SciFinder for our data).

Data Analytics: Provide dashboards with data insights. E.g. plots of the most common reagents, reaction yields distribution, etc. These analytics (with charts and histograms) underscore that we deeply analyzed the dataset. We can highlight, say, element distributions (a bar chart of how often each atom appears), or a timeline if patents include dates.

Each of these features is grounded in recent research
researchgate.net
researchgate.net
researchgate.net
nature.com
. By combining them, our project will not just perform a single task, but showcase a suite of capabilities – from highly accurate product prediction to insightful visualizations.

Interactive UI / Demo Ideas

To wow the judges, we must present these features in a cohesive, interactive interface:

Molecule Sketcher & Reaction Painter: Let the user draw reactant structures (or input SMILES). On-the-fly, the model predicts the product, which is rendered as a 2D/3D molecule next to the inputs. We can use JSME/Ketcher for drawing and NGL or MolView for 3D rendering. Display both the model’s predicted SMILES and the structural formula.

Change-Highlighting Animation: When showing the predicted reaction, animate the process: e.g. fade in/out bonds to indicate breaking/forming. Use the RXNMapper results to color-changing atoms. The UI could show the reaction arrow with moving electrons or highlights (inspired by FlowER’s concept of electron redistribution
nature.com
). This “movie” view of the reaction mechanism is visually engaging.

Reaction Space Map: Present a 2D scatterplot (UMAP/PCA) of reaction embeddings (colored by reaction class or yield). The user can hover over clusters to see example reactions in that region. This graph (perhaps network-style) makes the abstract “learned chemical space” concrete.

Network Graph of Chemistry: Build an interactive graph where nodes are unique compounds and edges are dataset reactions. Users can click a compound and see all reactions producing or consuming it. This graph view highlights connectivity and common substructures in the chemistry.

Search & Suggest Panel: A sidebar where the user types/pastes a SMILES or drug name; the app shows similar reactions from the database (by fingerprint similarity) or shows predicted outcome. Also suggest alternative reagents or catalysts (based on common reagents found in similar reactions).

Condition & Yield Predictor: If we extend to condition optimization, include sliders for temperature/catalyst level and plot predicted yield vs. condition. Even if actual condition data is sparse, demonstrating an “AI suggests optimal conditions” can be done by training on textual cues. Judges will be impressed by tuning knobs with immediate feedback.

Chatbot/Explainability: Include a “Q&A” box (possibly backed by GPT) that can answer queries about the predicted reaction. E.g. user asks “Why is this product formed?” or “What type of reaction is this?” and the system gives a chemistry-informed explanation. This shows advanced integration of AI with domain knowledge.

Comparison & Metrics Display: Show live model metrics (accuracy, confidence) for the current input. E.g. if multiple products are possible, give a probability bar-chart. Displaying “Top-3 predictions” with confidences emphasizes the model’s reliability.

Examples Gallery: Pre-load some famous reactions (Diels–Alder, Suzuki coupling, etc.) so judges can quickly pick and see if our model handles them correctly. This demonstrates coverage of real-world chemistry. A gallery slider with demo reactions ensures no embarrassments.

Visualization of Attention/Mapping: Show which atoms in the input the model attended to when predicting each part of the product. For instance, overlay attention scores on the drawn molecules (heatmap coloring). This transparency can be done using tools like BertViz adapted for SMILES.

By combining slick graphics (2D/3D molecule viewers, dynamic graphs, animations) with powerful backend ML, the demo will feel state-of-the-art. We will use HTML5/JavaScript frameworks (e.g. D3 for graphs, NGL for 3D molecules) to make it polished. The judges will literally see the chemistry happening step-by-step, with real-time interactivity (far beyond a static model output).

Why This Project Stands Out

Among the provided challenges, the SMILES reaction dataset (ID: Organic Chemistry Reaction Prediction) offers the richest opportunity for a multi-faceted demonstration. Unlike the more specialized synthetic-mass problem (ID09) or the medical image tasks (IDs 1–7) – which, while important, are well-trodden – our project spans NLP, graph learning, and chemical insights. We tap into cutting-edge research (transformer-based reaction models
researchgate.net
, graph neural nets
researchgate.net
, attention-based atom-mapping
researchgate.net
, physics-informed models
nature.com
) and present them in an integrated tool. Judges will see a “complete package”: a huge dataset handled by modern AI, with a beautiful, interactive UI that visualizes every aspect of the chemistry.

 

By citing leading works and delivering an interactive web app, we demonstrate both technical depth and polish. This combination – state-of-the-art algorithms and stunning visuals – will impress the judges and maximize our project’s impact.

 

Sources: Recent studies highlight the potential of such approaches: a transformer trained on public reaction data achieves ~97.5% product accuracy
researchgate.net
; graph-based models (GraphRXN) reach R²≈0.71 on yield tasks
researchgate.net
; unsupervised attention (RXNMapper) can accurately map atoms
researchgate.net
; and the FlowER model uses electron conservation for better predictions
nature.com
. These successes guide our feature set and validate that nearly every idea above has solid research backing.