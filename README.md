# GenSpellng_Bee
📝 GenLayer AI Spelling Bee
A fully decentralized, AI-driven Spelling Bee Game powered by GenLayer. Unlike traditional smart contracts that struggle with subjective data or natural language parsing, this application utilizes Intelligent Contracts to dynamically generate words, definitions, and contextual sentences, while using AI consensus to evaluate user submissions (including regional spelling variations like US vs. UK english).

🔗 Live Application: genspellingbee.lovable.app

🛠️ Interact in GenLayer Studio: Open in GenLayer Studio

🚀 How It Works (Architecture)
Traditional blockchains cannot easily store complete English dictionaries or evaluate natural language text strings without relying on expensive, centralized web2 oracles. GenLayer solves this by integrating Large Language Models (LLMs) directly into the consensus layer via GenVM.

1. Game State Management
The core state (scores, active words, and player strikes) is written deterministically to the GenLayer ledger using TreeMap storage.

2. Intelligent Generation via Consensus
When a player invokes request_word(difficulty), the contract executes an internal function wrapped in gl.eq_principle.strict_eq(). Multiple independent validator nodes process the natural language prompt, query an LLM, agree on a matching vocabulary word/definition layout, and return a cryptographic consensus to save the game data securely.

3. Graceful Linguistic Verification
If a player types centre instead of center, a traditional string match (==) fails. The submit_spelling routine passes the guess to GenLayer's decentralized AI validator ring to verify if the answer constitutes a globally accepted phonetic or regional variation, ensuring a fair, objective game loop on-chain.

🛠️ Intelligent Contract Code Layout
The contract is written in Python utilizing the GenLayer SDK (v0.2.x) framework specs.

Python
# { "Depends": "py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6" }
from genlayer import *
import json
import typing

class GenLayerSpellingBee(gl.Contract):
    player_scores: TreeMap[Address, u256]
    player_strikes: TreeMap[Address, u256]
    active_words: TreeMap[Address, str]

    def __init__(self):
        self.player_scores = TreeMap[Address, u256]()
        self.player_strikes = TreeMap[Address, u256]()
        self.active_words = TreeMap[Address, str]()

    @gl.public.write
    def start_new_game(self) -> str:
        """Resets the player profile stats to begin a fresh spelling session."""
        player = gl.message.sender
        self.player_scores[player] = u256(0)
        self.player_strikes[player] = u256(0)
        if player in self.active_words:
            del self.active_words[player]
        return "Game initialized!"

    # ... Full contract logic tracks word generation and strict_eq grading templates
💻 Quickstart: Running in GenLayer Studio
To experiment with, modify, or test the intelligent contract directly inside the simulator:

Open GenLayer Studio.

Click Import Contract or use the direct link provided above with address 0x63Bfa1201F0b4e95bc9f7f1473c8cB57d2afa0Ac.

Select your deployment environment (e.g., Local Simulator or Testnet Bradbury).

Click Deploy.

Interaction Walkthrough via Studio UI:
Step 1: Call start_new_game to set up your storage schema mappings.

Step 2: Call request_word with an argument string of "easy", "medium", or "hard". GenVM will return the definition and a sentence with a hidden [BLANK] segment.

Step 3: Pass your attempt to submit_spelling(user_guess="your_answer"). The UI will reflect your points update or tally a strike.

Step 4: Execute the read-only view get_my_stats at zero gas cost to confirm your progress metadata.

🌐 Frontend Integration
The user interface (genspellingbee.lovable.app) bridges web2 natural user flows with GenLayer JSON-RPC endpoints.

State Hydration: Reads game progress by mapping connected browser wallet instances to get_my_stats.

Action Dispatching: Automatically masks text entries and securely posts transaction payload requests straight to GenVM nodes for execution tracking.
