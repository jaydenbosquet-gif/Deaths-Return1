
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    background: linear-gradient(135deg, #1a0033 0%, #2d0052 50%, #1a0033 100%);
    color: #e0e0e0;
    overflow: hidden;
    min-height: 100vh;
}

#game-container {
    width: 100vw;
    height: 100vh;
    position: relative;
}

/* Screen Management */
.screen {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 10;
}

.screen.active {
    display: flex;
}

/* Menu Screen */
#menu-screen {
    background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 1000"><defs><pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse"><path d="M 40 0 L 0 0 0 40" fill="none" stroke="rgba(255,255,255,0.03)" stroke-width="1"/></pattern></defs><rect width="1000" height="1000" fill="%23150028"/><rect width="1000" height="1000" fill="url(%23grid)"/></svg>');
    background-attachment: fixed;
}

.menu-content, .story-content, .character-selection, .info-content {
    text-align: center;
    padding: 40px;
    background: rgba(0, 0, 0, 0.8);
    border: 2px solid #8b00ff;
    border-radius: 10px;
    box-shadow: 0 0 30px rgba(139, 0, 255, 0.5), inset 0 0 20px rgba(139, 0, 255, 0.1);
    max-width: 800px;
    animation: fadeIn 0.5s ease-in;
}

.character-selection {
    max-width: 1000px;
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: scale(0.95);
    }
    to {
        opacity: 1;
        transform: scale(1);
    }
}

.game-title {
    font-size: 4em;
    color: #ff1744;
    text-shadow: 0 0 20px #ff1744, 0 0 40px #8b00ff;
    margin-bottom: 10px;
    font-weight: bold;
    letter-spacing: 3px;
}

.subtitle {
    font-size: 1.2em;
    color: #b0b0b0;
    margin-bottom: 30px;
    font-style: italic;
}

.menu-buttons, .story-content {
    display: flex;
    flex-direction: column;
    gap: 15px;
    margin-top: 30px;
}

.story-content {
    max-width: 600px;
    gap: 20px;
}

#story-title {
    font-size: 2em;
    color: #ff1744;
    margin-bottom: 20px;
    text-shadow: 0 0 10px #ff1744;
}

#story-text {
    line-height: 1.8;
    font-size: 1.1em;
    text-align: justify;
    color: #d0d0d0;
}

/* Buttons */
.btn {
    padding: 15px 40px;
    font-size: 1.1em;
    border: 2px solid #8b00ff;
    background: transparent;
    color: #e0e0e0;
    cursor: pointer;
    border-radius: 5px;
    transition: all 0.3s ease;
    text-transform: uppercase;
    font-weight: bold;
    letter-spacing: 2px;
}

.btn-primary {
    background: linear-gradient(135deg, #8b00ff, #ff1744);
    color: #fff;
    box-shadow: 0 0 10px rgba(139, 0, 255, 0.5);
}

.btn-primary:hover {
    box-shadow: 0 0 20px rgba(139, 0, 255, 0.8), inset 0 0 10px rgba(255, 255, 255, 0.1);
    transform: scale(1.05);
}

.btn-secondary {
    background: rgba(139, 0, 255, 0.2);
}

.btn-secondary:hover {
    background: rgba(139, 0, 255, 0.4);
    transform: scale(1.05);
    box-shadow: 0 0 15px rgba(139, 0, 255, 0.6);
}

/* Character Selection */
.characters-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
    margin: 30px 0;
}

.character-card {
    background: rgba(139, 0, 255, 0.1);
    border: 2px solid #8b00ff;
    border-radius: 8px;
    padding: 20px;
    cursor: pointer;
    transition: all 0.3s ease;
    text-align: center;
}

.character-card:hover {
    background: rgba(139, 0, 255, 0.3);
    box-shadow: 0 0 20px rgba(139, 0, 255, 0.6);
    transform: scale(1.05);
}

.character-card h3 {
    color: #ff1744;
    margin-bottom: 5px;
    font-size: 1.3em;
}

.character-card .desc {
    color: #b0b0b0;
    font-size: 0.9em;
    margin-bottom: 15px;
}

.stats {
    display: flex;
    flex-direction: column;
    gap: 8px;
    font-size: 0.9em;
}

.stat {
    background: rgba(0, 0, 0, 0.3);
    padding: 8px;
    border-radius: 4px;
    color: #90ee90;
}

/* Game Screen */
.game-ui {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    background: linear-gradient(135deg, #0f001a 0%, #1a0033 100%);
    position: relative;
}

.hud {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(0, 0, 0, 0.7);
    padding: 15px 30px;
    border-bottom: 2px solid #8b00ff;
    gap: 20px;
}

.hud-left, .hud-right {
    flex: 1;
}

.hud-center {
    flex: 2;
    text-align: center;
}

.player-info {
    background: rgba(139, 0, 255, 0.1);
    padding: 10px 15px;
    border-radius: 5px;
    border: 1px solid #8b00ff;
}

.player-info h3 {
    color: #ff1744;
    margin-bottom: 8px;
    font-size: 1.1em;
}

.health-bar {
    width: 100%;
    height: 20px;
    background: #333;
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid #666;
    margin-bottom: 5px;
}

.health-fill {
    height: 100%;
    background: linear-gradient(90deg, #00ff00, #90ee90);
    width: 100%;
    transition: width 0.3s ease;
    box-shadow: 0 0 10px rgba(0, 255, 0, 0.5);
}

.health-fill.poisoned {
    background: linear-gradient(90deg, #ff00ff, #ff1744);
    box-shadow: 0 0 10px rgba(255, 0, 255, 0.5);
}

#health-text {
    font-size: 0.9em;
    color: #90ee90;
}

.hud-right {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
}

.hud-btn {
    padding: 8px 15px;
    background: rgba(139, 0, 255, 0.2);
    border: 1px solid #8b00ff;
    color: #e0e0e0;
    cursor: pointer;
    border-radius: 4px;
    transition: all 0.3s ease;
}

.hud-btn:hover {
    background: rgba(139, 0, 255, 0.5);
    box-shadow: 0 0 10px rgba(139, 0, 255, 0.5);
}

.main-game-area {
    flex: 1;
    overflow-y: auto;
    padding: 30px;
    display: flex;
    justify-content: center;
    align-items: center;
}

#game-content {
    background: rgba(0, 0, 0, 0.5);
    border: 2px solid #8b00ff;
    border-radius: 8px;
    padding: 30px;
    max-width: 800px;
    width: 100%;
    min-height: 300px;
    box-shadow: 0 0 20px rgba(139, 0, 255, 0.3);
}

#game-content h2 {
    color: #ff1744;
    margin-bottom: 20px;
    text-shadow: 0 0 10px #ff1744;
}

#game-content p {
    line-height: 1.8;
    margin-bottom: 15px;
    color: #d0d0d0;
}

#game-content .location-description {
    background: rgba(139, 0, 255, 0.1);
    padding: 15px;
    border-radius: 5px;
    border-left: 3px solid #ff1744;
    margin-bottom: 20px;
}

.location-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 20px;
}

.location-btn {
    padding: 10px 20px;
    background: rgba(139, 0, 255, 0.2);
    border: 1px solid #8b00ff;
    color: #e0e0e0;
    cursor: pointer;
    border-radius: 4px;
    transition: all 0.3s ease;
}

.location-btn:hover {
    background: rgba(139, 0, 255, 0.5);
    box-shadow: 0 0 10px rgba(139, 0, 255, 0.5);
}

/* Inventory */
.inventory-panel {
    position: absolute;
    bottom: 0;
    right: 0;
    width: 300px;
    height: 400px;
    background: rgba(0, 0, 0, 0.9);
    border: 2px solid #8b00ff;
    border-radius: 8px 8px 0 0;
    overflow-y: auto;
    z-index: 20;
    animation: slideUp 0.3s ease;
}

@keyframes slideUp {
    from {
        transform: translateY(100%);
    }
    to {
        transform: translateY(0);
    }
}

.inventory-panel.hidden {
    display: none !important;
}

.inventory-content {
    padding: 20px;
}

.inventory-content h3 {
    color: #ff1744;
    margin-bottom: 15px;
}

.inventory-item {
    background: rgba(139, 0, 255, 0.1);
    padding: 10px;
    margin-bottom: 10px;
    border-radius: 4px;
    border-left: 3px solid #8b00ff;
    cursor: pointer;
    transition: all 0.3s ease;
}

.inventory-item:hover {
    background: rgba(139, 0, 255, 0.3);
    box-shadow: 0 0 10px rgba(139, 0, 255, 0.3);
}

.inventory-item .name {
    color: #90ee90;
    font-weight: bold;
}

.inventory-item .desc {
    font-size: 0.8em;
    color: #b0b0b0;
}

/* Battle Screen */
.battle-container {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    background: linear-gradient(135deg, #2d0052 0%, #1a0033 100%);
    padding: 20px;
}

.battle-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 20px;
    gap: 20px;
}

.enemy-info {
    background: rgba(139, 0, 255, 0.2);
    padding: 15px;
    border: 2px solid #ff1744;
    border-radius: 8px;
    min-width: 300px;
}

.enemy-info h3 {
    color: #ff1744;
    margin-bottom: 10px;
    text-shadow: 0 0 10px #ff1744;
}

.enemy-health-bar {
    width: 100%;
    height: 25px;
    background: #333;
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid #666;
    margin-bottom: 8px;
}

#enemy-health-fill {
    height: 100%;
    background: linear-gradient(90deg, #ff1744, #ff6b6b);
    width: 100%;
    transition: width 0.3s ease;
    box-shadow: 0 0 10px rgba(255, 23, 68, 0.5);
}

.battle-timer {
    background: rgba(139, 0, 255, 0.2);
    padding: 15px;
    border: 2px solid #8b00ff;
    border-radius: 8px;
    text-align: center;
}

.battle-timer h4 {
    color: #8b00ff;
    margin-bottom: 10px;
}

.battle-timer p {
    font-size: 2em;
    color: #ff1744;
    font-weight: bold;
    text-shadow: 0 0 10px #ff1744;
}

.battle-arena {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 50px;
    margin-bottom: 20px;
    position: relative;
}

.enemy-sprite {
    font-size: 8em;
    animation: bounce 1s infinite;
}

@keyframes bounce {
    0%, 100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-20px);
    }
}

.battle-log {
    background: rgba(0, 0, 0, 0.6);
    border: 1px solid #666;
    border-radius: 5px;
    padding: 15px;
    max-height: 200px;
    overflow-y: auto;
    flex: 1;
}

.log-message {
    color: #d0d0d0;
    margin-bottom: 8px;
    font-size: 0.9em;
    line-height: 1.4;
}

.log-message.damage {
    color: #ff1744;
}

.log-message.heal {
    color: #90ee90;
}

.log-message.special {
    color: #ffd700;
}

.battle-actions {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
    margin-bottom: 15px;
}

.battle-btn {
    padding: 15px;
    background: linear-gradient(135deg, #8b00ff, #ff1744);
    border: 2px solid #8b00ff;
    color: #fff;
    cursor: pointer;
    border-radius: 5px;
    font-weight: bold;
    font-size: 1em;
    transition: all 0.3s ease;
    text-transform: uppercase;
}

.battle-btn:hover {
    box-shadow: 0 0 15px rgba(139, 0, 255, 0.8);
    transform: scale(1.05);
}

.affected-members {
    background: rgba(139, 0, 255, 0.1);
    border: 1px solid #8b00ff;
    border-radius: 5px;
    padding: 10px;
    color: #ff1744;
    font-size: 0.9em;
}

/* End Screen */
.end-content {
    background: rgba(0, 0, 0, 0.8);
    border: 2px solid #8b00ff;
    border-radius: 10px;
    padding: 40px;
    max-width: 700px;
    text-align: center;
    animation: fadeIn 0.5s ease-in;
}

#end-title {
    font-size: 3em;
    margin-bottom: 20px;
    text-shadow: 0 0 20px #ff1744;
}

#end-title.victory {
    color: #90ee90;
}

#end-title.defeat {
    color: #ff1744;
}

#end-message {
    font-size: 1.1em;
    line-height: 1.8;
    margin-bottom: 30px;
    color: #d0d0d0;
}

#end-rewards {
    background: rgba(139, 0, 255, 0.1);
    border: 1px solid #8b00ff;
    border-radius: 5px;
    padding: 20px;
    margin-bottom: 20px;
}

#end-rewards h3 {
    color: #ffd700;
    margin-bottom: 15px;
}

.reward-item {
    background: rgba(0, 0, 0, 0.3);
    padding: 10px;
    margin-bottom: 8px;
    border-radius: 4px;
    color: #90ee90;
}

/* Modal */
.modal {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.7);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 100;
}

.modal.hidden {
    display: none;
}

.modal-content {
    background: rgba(0, 0, 0, 0.9);
    border: 2px solid #8b00ff;
    border-radius: 10px;
    padding: 40px;
    text-align: center;
    max-width: 500px;
    animation: fadeIn 0.3s ease-in;
}

.modal-content h2 {
    color: #ff1744;
    margin-bottom: 30px;
    text-shadow: 0 0 10px #ff1744;
}

.controls-list {
    text-align: left;
    background: rgba(139, 0, 255, 0.1);
    padding: 20px;
    border-radius: 5px;
    margin-bottom: 20px;
}

.control-item {
    background: rgba(0, 0, 0, 0.3);
    padding: 10px;
    margin-bottom: 10px;
    border-radius: 4px;
    border-left: 3px solid #8b00ff;
}

.control-item strong {
    color: #ffd700;
}

/* Scrollbar Styling */
::-webkit-scrollbar {
    width: 8px;
}

::-webkit-scrollbar-track {
    background: rgba(139, 0, 255, 0.1);
}

::-webkit-scrollbar-thumb {
    background: #8b00ff;
    border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
    background: #ff1744;
}

/* Info Content */
.info-content {
    max-width: 600px;
    animation: fadeIn 0.5s ease-in;
}

.info-content h2 {
    color: #ff1744;
    margin-bottom: 20px;
    text-shadow: 0 0 10px #ff1744;
}

.info-content p {
    line-height: 1.8;
    color: #d0d0d0;
    margin-bottom: 15px;
}

/* Responsive */
@media (max-width: 768px) {
    .game-title {
        font-size: 2.5em;
    }

    .characters-grid {
        grid-template-columns: 1fr;
    }

    .battle-actions {
        grid-template-columns: repeat(2, 1fr);
    }

    .battle-arena {
        flex-direction: column;
        gap: 20px;
    }

    .enemy-sprite {
        font-size: 5em;
    }

    .inventory-panel {
        width: 100%;
    }
}
