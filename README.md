# AI-Powered-Notes-App
A smart React.js notes app with AI-powered summarization, modern UI, and seamless note management.
// App.jsx
import React, { useState } from "react";
import { Trash2, Edit3, Wand2 } from "lucide-react";

export default function App() {
  const [notes, setNotes] = useState([]);
  const [text, setText] = useState("");
  const [editingIndex, setEditingIndex] = useState(null);

  // Add or Edit Note
  const handleSave = () => {
    if (editingIndex !== null) {
      const updatedNotes = [...notes];
      updatedNotes[editingIndex] = text;
      setNotes(updatedNotes);
      setEditingIndex(null);
    } else {
      setNotes([...notes, text]);
    }
    setText("");
  };

  // Delete Note
  const handleDelete = (i) => {
    setNotes(notes.filter((_, index) => index !== i));
  };

  // Edit Note
  const handleEdit = (i) => {
    setText(notes[i]);
    setEditingIndex(i);
  };

  // AI Summarize Note
  const handleAISummarize = async (i) => {
    const note = notes[i];

    try {
      const response = await fetch("https://api.openai.com/v1/chat/completions", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          Authorization: `Bearer YOUR_OPENAI_API_KEY`, // 🔑 replace with your key
        },
        body: JSON.stringify({
          model: "gpt-3.5-turbo",
          messages: [
            { role: "system", content: "You are a helpful assistant." },
            { role: "user", content: `Summarize this note in simple words: ${note}` },
          ],
        }),
      });

      const data = await response.json();
      const aiSummary = data.choices[0].message.content;

      const updatedNotes = [...notes];
      updatedNotes[i] = `${note}\n\n✨ AI Summary: ${aiSummary}`;
      setNotes(updatedNotes);
    } catch (error) {
      alert("AI request failed. Check your API key or network.");
    }
  };

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <h1 className="text-3xl font-bold text-center mb-6">📝 AI-Powered Notes App</h1>

      {/* Input Area */}
      <div className="flex gap-2 mb-6">
        <input
          value={text}
          onChange={(e) => setText(e.target.value)}
          placeholder="Write your note..."
          className="flex-1 px-4 py-2 border rounded-lg"
        />
        <button
          onClick={handleSave}
          className="px-5 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700"
        >
          {editingIndex !== null ? "Update" : "Add"}
        </button>
      </div>

      {/* Notes List */}
      <div className="grid gap-4">
        {notes.map((note, i) => (
          <div
            key={i}
            className="bg-white p-4 rounded-xl shadow-md flex justify-between items-start"
          >
            <p className="whitespace-pre-wrap">{note}</p>
            <div className="flex gap-2">
              <button
                onClick={() => handleEdit(i)}
                className="text-blue-600 hover:text-blue-800"
              >
                <Edit3 />
              </button>
              <button
                onClick={() => handleAISummarize(i)}
                className="text-purple-600 hover:text-purple-800"
              >
                <Wand2 />
              </button>
              <button
                onClick={() => handleDelete(i)}
                className="text-red-600 hover:text-red-800"
              >
                <Trash2 />
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
