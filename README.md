# 華語學習 Chinese Learning Game

Vocabulary game for Traditional Chinese, built for my Mandarin class at UPTP (it counted for 20% of the final exam). Students practice alone with flashcards and quizzes, or join a live multiplayer battle from their phones, Kahoot style.

## Modes

- **Flashcards.** Flip cards with characters, pinyin, part of speech and meaning.
- **Quiz.** Timed questions with power-ups (50/50, freeze timer, double points, hint), streak bonuses and keys 1 to 4 for quick answers.
- **Battle.** The host creates a room and shares its code; everyone answers the same 10 questions with 15 seconds each, and a live leaderboard appears after every question.

Content: 72 words from lessons 7 and 8 of the course, loaded from `vocabulary.csv`, so adding a lesson means adding rows.

## How the battle works

```mermaid
sequenceDiagram
    participant H as Host phone
    participant S as Flask-SocketIO server
    participant P as Player phones
    H->>S: create_room
    S-->>H: room code
    P->>S: join_room(code)
    S-->>H: lobby_update
    H->>S: start_battle
    loop 10 questions, 15 s each
        S-->>H: new_question
        S-->>P: new_question
        P->>S: submit_answer
        S-->>H: answer_count
        S-->>P: show_leaderboard
    end
    S-->>P: battle_ended
```

- Rooms live in memory, keyed by a random code. Socket.IO rooms broadcast each question, answer count and leaderboard to every player in it.
- Background tasks pace the game: a short delay before the leaderboard, then the next question. Guard flags stop duplicate advances when several players answer at the same moment.
- Deployed on Render's free tier: one eventlet worker (rooms are in process memory) and long polling instead of WebSockets, which that tier handles reliably.

## Run it

```bash
git clone https://github.com/nicolasvargaszz/learn-chinese-game.git
cd learn-chinese-game
pip install -r requirements.txt
python app.py
```

For production: `gunicorn -c gunicorn.conf.py app:app` (see `render.yaml`).

## Tech

Python, Flask, Flask-SocketIO, eventlet, gunicorn, JavaScript, Tailwind CSS, Render.
