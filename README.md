<p align="center">
  <img src="docs/readme/project-art.webp" alt="Paper assistant inserting a suggestion into a lesson plan" width="220">
</p>

<h1 align="center">EduGauge AI Prototype</h1>

<p align="center"><strong>Test how generative responses fit alongside a teacher’s routine classroom workflows.</strong></p>

This EduGauge iteration packages Gemini-assisted features, attendance, peer feedback, and interactive analysis in a single Streamlit application. It records one runnable application snapshot and pins the framework and analysis libraries used for that iteration.

## Implementation

[EduGauge_app.py](EduGauge_app.py) contains the Gemini response helper, Streamlit session initialization, appearance controls, and sidebar navigation. The prototype uses pandas for data handling and Plotly for visualization.

## Run this version

From an activated Python virtual environment, install the [pinned dependencies](requirements.txt), then run the application.

```sh
python -m pip install -r requirements.txt
python -m streamlit run EduGauge_app.py
```

The application targets an earlier Gemini SDK and model configuration. Use credentials from your authorized development environment for any provider calls, and use sample data for the classroom workflows.

## Author

**Sole author** [Suraj Kumar](https://github.com/Suraj-creation).
