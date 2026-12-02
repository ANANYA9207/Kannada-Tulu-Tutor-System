INTERACTIVE AI TUTOR FOR KANNADA AND TULU VERNACULAR LITERACY
A Cognitive Mapping Approach


PROJECT TITLE
-------------
Interactive AI Tutor for Kannada and Tulu Vernacular Literacy:
A Cognitive Mapping Approach


TEAM MEMBERS
------------
+----+----------------------+-------------+
| No | Name                 | USN         |
+----+----------------------+-------------+
| 1  | Abdul Rehman Sayed   | 4CB23AI004  |
| 2  | Ananya U             | 4CB23AI012  |
| 3  | Akshay Bhat          | 4CB23AI020  |
+----+----------------------+-------------+


PROJECT DESCRIPTION
-------------------
This application is a speaking tutor that helps children learn to read Kannada
and Tulu. A child sees a letter, word or sentence, hears it spoken, responds
through the microphone and receives a pronunciation score. A prerequisite graph
selects the next lesson so that letters are learned before words, and words
before phrases and sentences.

The system runs locally. Speech recordings remain on the user's machine.


SOFTWARE AND TECHNOLOGIES USED
------------------------------
Programming language : Python
Framework            : Streamlit
Speech recognition   : Faster-Whisper / CTranslate2
Other libraries      : RapidFuzz, indic-transliteration, NetworkX, SQLite,
                       gTTS and Pillow


HOW TO RUN THE SOFTWARE
-----------------------
1. Open a terminal in the project folder.
2. Install the dependencies:

   pip install -r requirements.txt

3. Create the environment file and set a teacher PIN if needed:

   copy .env.example .env

4. Run the application:

   streamlit run app.py

5. Open http://localhost:8501 in a browser.


MAIN FEATURES
-------------
1. Separate Kannada and Tulu learning curricula.
2. Letter, word, number, phrase and sentence learning activities.
3. Tulu-Tigalari script display with Kannada support.
4. Pronunciation scoring with microphone-quality checks.
5. Adaptive lesson order through a prerequisite graph.
6. Teacher dashboard with class progress, student insights and CSV export.
7. Local/offline speech recognition after the language model is available.


CURRICULUM DATASET GENERATED
----------------------------
The project uses a custom Kannada and Tulu literacy curriculum dataset generated
for this application. The dataset includes vocabulary, letter-to-word mappings,
look-alike-word validation data and speech-recognition transcript data.

+---------------------+----------------------------------+-------------------------------------------+
| File                | Purpose                          | Details                                   |
+---------------------+----------------------------------+-------------------------------------------+
| vocabulary.csv      | Main learning curriculum         | Kannada and Tulu letters, words, numbers, |
|                     |                                  | phrases and sentences                     |
| letter_words.csv    | Letter-to-word mapping           | Words grouped by their letter family      |
| lookalike_words.csv | Pronunciation validation         | Similar-looking words rejected as wrong   |
| asr_transcripts.json| Speech recognition test data     | Expected speech transcripts               |
+---------------------+----------------------------------+-------------------------------------------+

Dataset folder in this project: data


PROJECT STRUCTURE
-----------------
app.py                    Main Streamlit application
tutor/                    Application modules for lessons, authentication,
                          database, pronunciation and user interface
scripts/                  Dataset-generation, model-conversion and utility scripts
tests/                    Automated tests and validation scripts
data/                     Generated curriculum data, audio and image resources
requirements.txt          Python dependency list


TESTING
-------
Run the standard test suite with:

   python run_tests.py

Run the complete test suite, including recogniser validation, with:

   python run_tests.py --full


CONFIGURATION
-------------
+-----------------------+------------------------------------------------------+
| Variable              | Purpose                                              |
+-----------------------+------------------------------------------------------+
| TUTOR_TEACHER_PIN     | Secret required to create a teacher account          |
| TUTOR_DB_PATH         | Location of the SQLite database                      |
| TUTOR_WHISPER_MODEL   | Speech-model size, Hub ID or local model path        |
| TUTOR_MIC_GATE        | Set to off to bypass the microphone check            |
| TUTOR_SKIP_WARMUP     | Skip speech-model loading at application start-up    |
+-----------------------+------------------------------------------------------+

IMPORTANT: Do not share the .env file because it may contain the teacher PIN.
