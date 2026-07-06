<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nexus | Student Research Hub</title>
    <style>
        /* Modern Reset and CSS Variables */
        :root {
            --bg-primary: #020617;
            --bg-surface: #0f172a;
            --text-main: #f1f5f9;
            --text-muted: #94a3b8;
            --accent: #4ade80;
            --accent-hover: #166534;
            --border-color: #1e293b;
            --radius: 8px;
            --transition: all 0.2s ease-in-out;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-primary);
            color: var(--text-main);
            line-height: 1.6;
        }

        /* Layout Architecture */
        header {
            background-color: var(--bg-surface);
            border-bottom: 1px solid var(--border-color);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--text-main);
            text-decoration: none;
            letter-spacing: -0.05em;
        }

        .logo span {
            color: var(--accent);
        }

        .nav-actions {
            display: flex;
            gap: 1rem;
        }

        .btn {
            padding: 0.5rem 1rem;
            border-radius: var(--radius);
            font-size: 0.9rem;
            font-weight: 500;
            cursor: pointer;
            transition: var(--transition);
            border: none;
            text-decoration: none;
        }

        .btn-primary {
            background-color: var(--accent);
            color: #000;
        }

        .btn-primary:hover {
            background-color: var(--accent-hover);
            color: #fff;
        }

        .btn-secondary {
            background-color: transparent;
            color: var(--text-muted);
            border: 1px solid var(--border-color);
        }

        .btn-secondary:hover {
            background-color: var(--bg-primary);
            color: var(--text-main);
        }

        /* Main Content Grid */
        .container {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 2rem;
            display: grid;
            grid-template-columns: 240px 1fr;
            gap: 2rem;
        }

        /* Sidebar Navigation */
        .sidebar {
            position: sticky;
            top: 5rem;
            height: fit-content;
        }

        .category-list {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 0.25rem;
        }

        .category-btn {
            width: 100%;
            text-align: left;
            padding: 0.75rem 1rem;
            border: none;
            background: none;
            border-radius: var(--radius);
            font-size: 0.95rem;
            color: var(--text-muted);
            cursor: pointer;
            transition: var(--transition);
            font-weight: 500;
        }

        .category-btn:hover, .category-btn.active {
            background-color: #1e293b;
            color: var(--accent);
        }

        /* Research Feed & Cards */
        .feed-header {
            margin-bottom: 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .feed-header h2 {
            font-size: 1.5rem;
            font-weight: 600;
        }

        .articles-grid {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .card {
            background-color: var(--bg-surface);
            border: 1px solid var(--border-color);
            border-radius: var(--radius);
            padding: 1.75rem;
            transition: var(--transition);
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -1px rgba(0,0,0,0.06);
        }

        .card:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 20px -8px rgba(0,255,100,0.1);
            border-color: var(--accent);
        }

        .card-meta {
            display: flex;
            gap: 1rem;
            align-items: center;
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 0.75rem;
        }

        .badge {
            background-color: #1e293b;
            color: var(--accent);
            padding: 0.25rem 0.5rem;
            border-radius: 4px;
            font-weight: 600;
            text-transform: uppercase;
            font-size: 0.75rem;
            letter-spacing: 0.05em;
        }

        .card-title {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--text-main);
        }

        .card-excerpt {
            color: var(--text-muted);
            font-size: 0.95rem;
            margin-bottom: 1.25rem;
        }

        /* Modal / Form Styles */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(8px);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background-color: var(--bg-surface);
            padding: 2.5rem;
            border-radius: var(--radius);
            width: 100%;
            max-width: 600px;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.5);
            border: 1px solid var(--border-color);
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .form-group {
            margin-bottom: 1.25rem;
        }

        .form-group label {
            display: block;
            font-size: 0.875rem;
            font-weight: 500;
            margin-bottom: 0.5rem;
            color: var(--text-main);
        }

        .form-group input, .form-group select, .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid var(--border-color);
            border-radius: var(--radius);
            font-family: inherit;
            font-size: 0.95rem;
            background-color: var(--bg-primary);
            color: var(--text-main);
        }

        .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
            outline: none;
            border-color: var(--accent);
            background-color: var(--bg-surface);
            box-shadow: 0 0 0 1px var(--accent);
        }

        .form-actions {
            display: flex;
            justify-content: flex-end;
            gap: 1rem;
            margin-top: 2rem;
        }

        /* Empty Feed Interface styling */
        .empty-state {
            padding: 4rem 2rem;
            text-align: center;
            color: var(--text-muted);
            background: var(--bg-surface);
            border: 1px dashed var(--border-color);
            border-radius: var(--radius);
        }

        .empty-state h4 {
            color: var(--text-main);
            font-size: 1.1rem;
            margin-bottom: 0.5rem;
        }

        @media (max-width: 768px) {
            .container {
                grid-template-columns: 1fr;
            }
            .sidebar {
                position: static;
            }
            .category-list {
                flex-direction: row;
                overflow-x: auto;
                padding-bottom: 0.5rem;
            }
            .category-btn {
                white-space: nowrap;
            }
        }
    </style>
</head>
<body>

    <!-- Top Navigation Bar -->
    <header>
        <div class="nav-container">
            <a href="#" class="logo">Nexus<span>.</span>Hub</a>
            <div class="nav-actions">
                <button class="btn btn-primary" id="openPublishModal">Publish Research</button>
            </div>
        </div>
    </header>

    <!-- App Body -->
    <div class="container">
        
        <!-- Structural Sidebar for Categories -->
        <aside class="sidebar">
            <ul class="category-list">
                <li><button class="category-btn active" data-category="all">All Disciplines</button></li>
                <li><button class="category-btn" data-category="math">Mathematics</button></li>
                <li><button class="category-btn" data-category="science">Science</button></li>
                <li><button class="category-btn" data-category="history">History</button></li>
                <li><button class="category-btn" data-category="other">Other Fields</button></li>
            </ul>
        </aside>

        <!-- Main Feed Window -->
        <main>
            <div class="feed-header">
                <h2 id="feedTitle">All Disciplines</h2>
            </div>
            <div class="articles-grid" id="articlesGrid">
                <!-- Dynamic Content Injected Here -->
            </div>
        </main>
    </div>

    <!-- Submission Modal Window -->
    <div class="modal" id="publishModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Submit Research Paper</h3>
            </div>
            <form id="publishForm">
                <div class="form-group">
                    <label for="paperTitle">Paper Title</label>
                    <input type="text" id="paperTitle" required placeholder="e.g., Quantum Dot Synthesis in Meso-Scale Reactors">
                </div>
                <div class="form-group">
                    <label for="paperAuthor">Author Name</label>
                    <input type="text" id="paperAuthor" required placeholder="Your Name">
                </div>
                <div class="form-group">
                    <label for="paperCategory">Academic Field</label>
                    <select id="paperCategory" required>
                        <option value="math">Mathematics</option>
                        <option value="science">Science</option>
                        <option value="history">History</option>
                        <option value="other">Other Fields</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="paperAbstract">Abstract / Excerpt</label>
                    <textarea id="paperAbstract" rows="5" required placeholder="Briefly summarize your methodologies and core findings..."></textarea>
                </div>
                <div class="form-actions">
                    <button type="button" class="btn btn-secondary" id="closePublishModal">Cancel</button>
                    <button type="submit" class="btn btn-primary">Publish Manuscript</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Application Controller Logic -->
    <script>
        // Start with an empty list—no fake data populated.
        let papers = JSON.parse(localStorage.getItem('student_research')) || [];
        let currentFilter = 'all';

        // DOM elements
        const articlesGrid = document.getElementById('articlesGrid');
        const categoryButtons = document.querySelectorAll('.category-btn');
        const feedTitle = document.getElementById('feedTitle');
        const publishModal = document.getElementById('publishModal');
        const openModalBtn = document.getElementById('openPublishModal');
        const closeModalBtn = document.getElementById('closePublishModal');
        const publishForm = document.getElementById('publishForm');

        // Render function
        function renderPapers() {
            articlesGrid.innerHTML = '';
            
            const filtered = currentFilter === 'all' 
                ? papers 
                : papers.filter(p => p.category === currentFilter);

            // Clean empty state interface
            if (filtered.length === 0) {
                articlesGrid.innerHTML = `
                    <div class="empty-state">
                        <h4>No papers published yet</h4>
                        <p>Be the first to upload a manuscript in this category.</p>
                    </div>
                `;
                return;
            }

            // Render clean layout cards
            filtered.forEach(paper => {
                const card = document.createElement('article');
                card.className = 'card';
                card.innerHTML = `
                    <div class="card-meta">
                        <span class="badge">${paper.category}</span>
                        <span>By ${paper.author}</span>
                        <span>•</span>
                        <span>${paper.date}</span>
                    </div>
                    <h3 class="card-title">${paper.title}</h3>
                    <p class="card-excerpt">${paper.abstract}</p>
                    <button class="btn btn-secondary" style="font-size: 0.8rem; padding: 0.4rem 0.8rem;">Read Full Paper</button>
                `;
                articlesGrid.appendChild(card);
            });
        }

        // Category Filter Controller
        categoryButtons.forEach(btn => {
            btn.addEventListener('click', () => {
                categoryButtons.forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                currentFilter = btn.dataset.category;
                feedTitle.textContent = btn.textContent;
                renderPapers();
            });
        });

        // Modal Controls
        openModalBtn.addEventListener('click', () => publishModal.classList.add('active'));
        closeModalBtn.addEventListener('click', () => {
            publishModal.classList.remove('active');
            publishForm.reset();
        });

        // Form Submission Handler
        publishForm.addEventListener('submit', (e) => {
            e.preventDefault();

            const newPaper = {
                id: Date.now(),
                title: document.getElementById('paperTitle').value,
                author: document.getElementById('paperAuthor').value,
                category: document.getElementById('paperCategory').value,
                date: new Date().toLocaleDateString('en-US', { month: 'long', day: 'numeric', year: 'numeric' }),
                abstract: document.getElementById('paperAbstract').value
            };

            papers.unshift(newPaper);
            localStorage.setItem('student_research', JSON.stringify(papers));
            
            // UI Reset
            publishModal.classList.remove('active');
            publishForm.reset();
            renderPapers();
        });

        // Initialize application view
        renderPapers();
    </script>
</body>
</html>
