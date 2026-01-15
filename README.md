# KI Wiederholungsfragen

## 1. ML Grundlagen

- Definieren Sie, was maschinelles Lernen ist.
- Definieren und unterscheiden Sie überwachtes und unüberwachtes Lernen.
- Definieren und unterscheiden Sie Klassifikation und Regression.
- Identifizieren Sie Klassifikations- und Regressionsaufgaben.
- Erklären Sie die lineare Regression, einschließlich der Modellgleichung.
- Erklären Sie die logistische Regression, einschließlich der Modellgleichung (Sigmoid).
- Nennen Sie 3 ML-Methoden außer neuronalen Netzen, LinReg und LogReg.
- Beschreiben Sie ein weiteres überwachtes Modell Ihrer Wahl in wenigen Sätzen.
- Erklären Sie, was Feature Engineering ist und warum es bei der Modellierung wichtig ist.
- Nennen Sie 3 Feature-Engineering-Methoden.

## 2. Künstliche Neuronale Netze

- Zeichnen und beschriften Sie die Struktur eines Multi-Layer Perceptrons.
- Berechnen Sie manuell die Ausgabe eines einfachen zweischichtigen MLPs aus gegebenen Eingaben und Gewichten als ganzzahlige Werte.
- Unterscheiden Sie lineare und nichtlineare Modelle.
- Zeichnen und identifizieren Sie Aktivierungsfunktionen: Stufenfunktion, Sigmoid, tanH, ReLU.
- Erklären Sie, was die SoftMax-Aktivierungsfunktion macht.
- Berechnen Sie die Anzahl der Parameter in einer vollständig verbundenen (Dense) Schicht.
- Zählen Sie Vorteile der Verwendung von Bibliotheken wie TensorFlow oder PyTorch auf.
- Beschreiben Sie eine praktische Anwendung von NNs außer CNNs oder LLMs in wenigen Sätzen.
- Zählen Sie einige Hyperparameter von NNs auf.
- Nennen Sie, was John Hopfield und Geoffrey Hinton erreicht haben.

## 3. Training von neuronalen Netzen

- Zeichnen Sie eine ideale Lernkurve für ein Training von neuronalen Netzen.
- Zeichnen Sie eine Genauigkeitskurve während des NN-Trainings.
- Interpretieren Sie typische Lern-/Genauigkeitskurven.
- Erklären Sie, warum die Skalierung von Daten beim Training von NNs wichtig ist.
- Definieren Sie Überanpassung und Unteranpassung.
- Erkennen Sie Überanpassung aus Modelltrainingsergebnissen.
- Erklären Sie, warum viele NNs wahrscheinlich überanpassen, wenn sie lange genug trainiert werden.
- Definieren Sie den mittleren quadratischen Fehler (MSE) und seine Verwendung (mit Gleichung).
- Definieren Sie die binäre Kreuzentropie und ihre Verwendung (mit Gleichung).
- Definieren Sie Regularisierung.
- Nennen Sie 3 Regularisierungsmethoden, die beim Training von NNs verwendet werden können.

## 4. Modellevaluation

- Unterscheiden Sie Trainings-, Validierungs- und Testdatensätze.
- Beschreiben Sie, was Datenleckage aus dem Testdatensatz ist.
- Identifizieren Sie Metriken für Klassifikations- und Regressionsprobleme.
- Berechnen Sie die Genauigkeit aus einer Konfusionsmatrix.
- Berechnen Sie TP, FP, TN, FN aus einer Konfusionsmatrix.
- Beschreiben Sie Vor- und Nachteile von Genauigkeit gegenüber binärer Kreuzentropie.
- Definieren Sie den mittleren absoluten Fehler (MAE).
- Vergleichen Sie zwei Klassifikationsmodelle anhand ihrer ROC-Kurve.
- Definieren Sie Modelldrift oder Datendrift.
- Beschreiben Sie eine Evaluationsmethode, die für LLMs verwendet wird.

## 5. Gradientenabstieg und Backpropagation

- Schreiben Sie die Gleichung für den Gradientenabstieg.
- Beschriften Sie ein Bild der Gradientenabstiegsoptimierung (siehe Material).
- Erklären Sie, warum die optimalen Parameter nicht analytisch gefunden werden können (durch Verwendung der 2. Ableitung).
- Beschreiben Sie, was während einer Trainingsepoche passiert, in wenigen Stichpunkten.
- Erklären Sie, warum es notwendig ist, Modellparameter auf zufällige Gewichte statt auf Null zu setzen.
- Beschreiben Sie, was passiert, wenn die Lernrate zu hoch oder zu niedrig ist.
- Definieren Sie stochastischen Gradientenabstieg.
- Definieren Sie Mini-Batch-Gradientenabstieg.
- Beschreiben Sie, was Backpropagation ist, in wenigen Sätzen.
- Beschreiben Sie das Problem des verschwindenden Gradienten in einem Satz.

## 6. CNNs

- Zeichnen und beschriften Sie die Struktur eines typischen CNNs (z.B. VGG-16).
- Verwenden Sie die Begriffe: Convolutional Kernel, Filter, Feature-Map, Pooling, Flattening.
- Berechnen Sie das Ergebnis eines 3x3 CNN-Kernels aus gegebenen ganzzahligen Gewichten.
- Berechnen Sie das Ergebnis einer MaxPooling- oder AveragePooling-Schicht.
- Nennen Sie Vorteile von CNNs gegenüber MLPs.
- Nennen Sie Vor- und Nachteile von vortrainierten CNNs.
- Beschreiben Sie, was Datenaugmentierung ist.
- Beschreiben Sie, was Transfer Learning ist.
- Definieren Sie, was Bildsegmentierung ist.
- Beschreiben Sie eine praktische Anwendung von CNNs in wenigen Sätzen.

## 7. Text und Embeddings

- Beschreiben Sie, wofür Kosinusähnlichkeit verwendet wird, ihre Eingabe und Ausgabe.
- Definieren Sie, was Embeddings sind.
- Erklären Sie, warum Embeddings nützlich sind.
- Zählen Sie 3 Anwendungen von Text-Embeddings auf.
- Definieren Sie Tokenisierung.
- Beschreiben Sie kurz, was Kontextlänge ist.
- Erklären Sie semantische Ähnlichkeit in wenigen Sätzen.
- Geben Sie Beispiele für hohe, niedrige und moderate semantische Ähnlichkeit.

## 8. LLMs und Prompting

- Nennen Sie 2 Hyperparameter von LLMs und was sie bewirken.
- Erklären Sie den Unterschied zwischen einem Embedding-Modell und einem generativen Modell.
- Nennen Sie 2 kommerzielle und 2 Open-Source-LLMs.
- Erklären Sie, was das 8B/12B/32B Parametermodell bedeutet.
- Unterscheiden Sie Co-Pilot und Agenten.
- Beschreiben Sie, was Prompting ist, in wenigen Sätzen.
- Erklären Sie 3 beliebige Prompt-Engineering-Techniken anhand von Beispielen.
- Erklären Sie, warum Prompt Engineering wichtig ist.
- Nennen Sie typische Anwendungsfälle für CursorAI, GPT-4, vaderSentiment und LLaMa.
