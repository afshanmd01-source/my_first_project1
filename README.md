<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Abhiruchi — Hotel & Restaurant Management System</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --sidebar-bg: #23130C;
      --sidebar-hover: #321C13;
      --accent-rust: #9E2A14;
      --accent-rust-hover: #832210;
      --badge-gold: #D49B35;
      --canvas-bg: #FAF6EE;
      --card-bg: #FCF9F3;
      --card-booked-bg: #EFEAE1;
      --text-primary: #1C120D;
      --text-secondary: #6E6259;
      --text-light: #F8F5EE;
      --border-dark: #2A1A14;
      --border-subtle: #DFD6C7;
      --dot-muted: #CFC4B6;
      --status-green: #2E6F40;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--canvas-bg);
      color: var(--text-primary);
      display: flex;
      min-height: 100vh;
      font-variant-numeric: tabular-nums;
    }

    h1, h2, h3, .serif {
      font-family: 'Playfair Display', Georgia, serif;
    }

    /* Sidebar */
    .sidebar {
      width: 240px;
      background-color: var(--sidebar-bg);
      color: var(--text-light);
      display: flex;
      flex-direction: column;
      padding: 28px 18px;
      position: fixed;
      top: 0;
      bottom: 0;
      left: 0;
      z-index: 40;
      transition: transform 0.25s ease;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 0 8px 32px;
    }

    .brand-badge {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background-color: var(--badge-gold);
      color: var(--sidebar-bg);
      font-family: 'Playfair Display', serif;
      font-weight: 800;
      font-size: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .brand-name {
      font-family: 'Playfair Display', serif;
      font-size: 23px;
      font-weight: 700;
      letter-spacing: 0.2px;
      color: var(--text-light);
    }

    .nav-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 6px;
      flex: 1;
    }

    .nav-btn {
      width: 100%;
      text-align: left;
      background: transparent;
      border: none;
      color: #E7DFD3;
      font-family: 'Inter', sans-serif;
      font-size: 15px;
      font-weight: 500;
      padding: 12px 16px;
      border-radius: 10px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      transition: background 0.15s ease, color 0.15s ease;
    }

    .nav-btn:hover {
      background-color: var(--sidebar-hover);
      color: #FFFFFF;
    }

    .nav-btn.active {
      background-color: var(--accent-rust);
      color: #FFFFFF;
      font-weight: 600;
    }

    .nav-pill-count {
      font-size: 11px;
      background: rgba(255, 255, 255, 0.15);
      padding: 2px 7px;
      border-radius: 999px;
    }

    .sidebar-footer {
      border-top: 1px solid rgba(248, 245, 238, 0.12);
      padding-top: 16px;
      font-size: 12px;
      color: #B8ACA0;
      padding-left: 8px;
    }

    /* Main Content */
    .main-wrapper {
      margin-left: 240px;
      flex: 1;
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 20px 36px;
      border-bottom: 1px solid var(--border-subtle);
      background-color: var(--canvas-bg);
      position: sticky;
      top: 0;
      z-index: 20;
      gap: 16px;
      flex-wrap: wrap;
    }

    .mobile-menu-btn {
      display: none;
      background: var(--sidebar-bg);
      color: var(--text-light);
      border: none;
      padding: 8px 12px;
      border-radius: 8px;
      font-size: 14px;
      cursor: pointer;
    }

    .topbar-meta {
      display: flex;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .badge-chip {
      font-size: 12px;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid var(--border-subtle);
      background: var(--card-bg);
      color: var(--text-secondary);
    }

    .btn {
      font-family: 'Inter', sans-serif;
      font-size: 13.5px;
      font-weight: 600;
      padding: 9px 16px;
      border-radius: 9px;
      border: 1px solid var(--border-dark);
      cursor: pointer;
      transition: all 0.15s ease;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn-primary {
      background-color: var(--accent-rust);
      color: #FFFFFF;
      border-color: var(--accent-rust);
    }

    .btn-primary:hover {
      background-color: var(--accent-rust-hover);
    }

    .btn-outline {
      background-color: var(--card-bg);
      color: var(--text-primary);
    }

    .btn-outline:hover {
      background-color: #F0E8DA;
    }

    .btn-sm {
      padding: 6px 12px;
      font-size: 12.5px;
    }

    .content-area {
      padding: 32px 36px 56px;
      max-width: 1280px;
      width: 100%;
    }

    .page-header {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      margin-bottom: 26px;
      gap: 16px;
      flex-wrap: wrap;
    }

    .page-title {
      font-size: 36px;
      font-weight: 800;
      color: var(--text-primary);
      line-height: 1.15;
    }

    .page-subtitle {
      font-size: 14px;
      color: var(--text-secondary);
      margin-top: 4px;
    }

    /* Filter Bar */
    .filter-bar {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 24px;
      flex-wrap: wrap;
    }

    .pill-filter {
      padding: 7px 14px;
      border-radius: 999px;
      border: 1px solid var(--border-subtle);
      background: var(--card-bg);
      color: var(--text-secondary);
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
    }

    .pill-filter.active {
      background: var(--sidebar-bg);
      color: var(--text-light);
      border-color: var(--sidebar-bg);
    }

    /* Table Slots Grid (Matches Reference UI) */
    .table-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 20px;
    }

    .table-card {
      background-color: var(--card-bg);
      border: 1.5px solid var(--border-dark);
      border-radius: 14px;
      padding: 20px 22px;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-height: 126px;
    }

    .table-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(35, 19, 12, 0.08);
    }

    .table-card.booked {
      background-color: var(--card-booked-bg);
    }

    .table-card-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
    }

    .table-name {
      font-size: 18px;
      font-weight: 700;
      color: var(--text-primary);
    }

    .table-status {
      font-size: 12.5px;
      font-weight: 600;
    }

    .table-status.available {
      color: var(--status-green);
    }

    .table-status.booked {
      color: var(--text-secondary);
    }

    .seat-dots {
      display: flex;
      align-items: center;
      gap: 6px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }

    .seat-dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background-color: var(--accent-rust);
    }

    .table-card.booked .seat-dot {
      background-color: var(--dot-muted);
    }

    .table-seats-label {
      font-size: 13px;
      color: var(--text-secondary);
      font-weight: 500;
    }

    /* Generic Cards & Grids */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 20px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 20px;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 16px;
      margin-bottom: 28px;
    }

    .card {
      background: var(--card-bg);
      border: 1.5px solid var(--border-dark);
      border-radius: 14px;
      padding: 20px;
    }

    .kpi-label {
      font-size: 12.5px;
      color: var(--text-secondary);
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    .kpi-value {
      font-family: 'Playfair Display', serif;
      font-size: 30px;
      font-weight: 800;
      margin-top: 6px;
      color: var(--text-primary);
    }

    /* Forms & Inputs */
    .form-group {
      margin-bottom: 14px;
    }

    .form-label {
      display: block;
      font-size: 12.5px;
      font-weight: 600;
      margin-bottom: 5px;
      color: var(--text-primary);
    }

    .form-control {
      width: 100%;
      padding: 9px 12px;
      border-radius: 8px;
      border: 1px solid var(--border-dark);
      background: #FFFFFF;
      font-family: 'Inter', sans-serif;
      font-size: 14px;
      color: var(--text-primary);
    }

    /* Tables */
    .data-table {
      width: 100%;
      border-collapse: collapse;
      background: var(--card-bg);
      border: 1.5px solid var(--border-dark);
      border-radius: 12px;
      overflow: hidden;
    }

    .data-table th, .data-table td {
      padding: 12px 16px;
      text-align: left;
      border-bottom: 1px solid var(--border-subtle);
      font-size: 13.5px;
    }

    .data-table th {
      background: #EFE8DC;
      font-weight: 700;
      color: var(--text-primary);
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(28, 18, 13, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 60;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: var(--canvas-bg);
      border: 1.5px solid var(--border-dark);
      border-radius: 16px;
      max-width: 540px;
      width: 100%;
      max-height: 90vh;
      overflow-y: auto;
      padding: 26px;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.25);
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .close-btn {
      background: transparent;
      border: none;
      font-size: 22px;
      cursor: pointer;
      color: var(--text-secondary);
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: var(--sidebar-bg);
      color: var(--text-light);
      padding: 12px 18px;
      border-radius: 10px;
      border-left: 4px solid var(--badge-gold);
      font-size: 13.5px;
      font-weight: 500;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
      transform: translateY(120%);
      opacity: 0;
      transition: all 0.25s ease;
      z-index: 80;
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    .veg-dot {
      display: inline-block;
      width: 10px;
      height: 10px;
      border-radius: 2px;
      border: 1.5px solid #2E6F40;
      background: #2E6F40;
      margin-right: 6px;
    }

    .nonveg-dot {
      display: inline-block;
      width: 10px;
      height: 10px;
      border-radius: 2px;
      border: 1.5px solid #9E2A14;
      background: #9E2A14;
      margin-right: 6px;
    }

    @media (max-width: 960px) {
      .table-grid, .grid-3 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .grid-4 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 720px) {
      .sidebar {
        transform: translateX(-100%);
      }
      .sidebar.open {
        transform: translateX(0);
      }
      .main-wrapper {
        margin-left: 0;
      }
      .mobile-menu-btn {
        display: inline-block;
      }
      .table-grid, .grid-3, .grid-2, .grid-4 {
        grid-template-columns: 1fr;
      }
      .content-area {
        padding: 22px 18px 48px;
      }
      .topbar {
        padding: 14px 18px;
      }
    }

    @media print {
      .sidebar, .topbar, .no-print {
        display: none !important;
      }
      .main-wrapper {
        margin-left: 0;
      }
    }
  </style>
</head>
<body>

  <!-- Left Navigation Sidebar -->
  <aside class="sidebar" id="sidebar">
    <div class="brand">
      <div class="brand-badge">A</div>
      <span class="brand-name">Abhiruchi</span>
    </div>

    <ul class="nav-list" id="navList">
      <li><button class="nav-btn" data-tab="home">Home</button></li>
      <li><button class="nav-btn" data-tab="menu">Menu</button></li>
      <li><button class="nav-btn" data-tab="recipe">Recipe</button></li>
      <li><button class="nav-btn" data-tab="startups">Start-ups</button></li>
      <li><button class="nav-btn active" data-tab="booking">Table booking</button></li>
      <li><button class="nav-btn" data-tab="dinein">Dine in <span class="nav-pill-count" id="dineInBadge">2</span></button></li>
    </ul>

    <div class="sidebar-footer">
      Abhiruchi Hospitality Suite<br />
      Floor &amp; Kitchen Live Sync
    </div>
  </aside>

  <!-- Main Workspace -->
  <div class="main-wrapper">
    <header class="topbar">
      <div class="topbar-meta">
        <button class="mobile-menu-btn" onclick="toggleSidebar()">☰ Menu</button>
        <span class="badge-chip" id="liveClock">Dinner Service • 07:30 PM</span>
        <span class="badge-chip" id="topAvailabilityChip">7 / 9 Tables Open</span>
      </div>
      <div class="topbar-meta">
        <button class="btn btn-outline btn-sm" onclick="switchTab('bills')">
          Bills &amp; Payments (<span id="pendingBillsCount">2</span>)
        </button>
        <button class="btn btn-primary btn-sm" onclick="openQuickBookingModal()">
          + New Slot Booking
        </button>
      </div>
    </header>

    <main class="content-area" id="appContent"></main>
  </div>

  <!-- Interactive Modal -->
  <div class="modal-backdrop" id="modalBackdrop" onclick="closeModalOnBackdrop(event)">
    <div class="modal" id="modalBody"></div>
  </div>

  <!-- Toast Notification -->
  <div class="toast" id="toast"></div>

  <script>
    // --- APPLICATION STATE ---
    const state = {
      activeTab: 'booking',
      selectedSlot: '07:30 PM',
      tableFilter: 'all',
      menuCategory: 'All',
      recipeSearch: '',
      recipeScale: 1,
      selectedRecipeId: 1,
      timeSlots: ['12:30 PM', '02:00 PM', '07:30 PM', '09:00 PM'],

      // Matches reference image: 9 tables, Tables 3 & 7 booked by default on 07:30 PM
      tablesBySlot: {
        '07:30 PM': [
          { id: 1, name: 'Table 1', seats: 2, status: 'Available', guest: null },
          { id: 2, name: 'Table 2', seats: 4, status: 'Available', guest: null },
          { id: 3, name: 'Table 3', seats: 4, status: 'Booked', guest: { name: 'Rohan Kulkarni', phone: '+91 98450 11223', party: 4, notes: 'Window preference' } },
          { id: 4, name: 'Table 4', seats: 2, status: 'Available', guest: null },
          { id: 5, name: 'Table 5', seats: 6, status: 'Available', guest: null },
          { id: 6, name: 'Table 6', seats: 4, status: 'Available', guest: null },
          { id: 7, name: 'Table 7', seats: 2, status: 'Booked', guest: { name: 'Ananya Sharma', phone: '+91 99001 44556', party: 2, notes: 'Anniversary dinner' } },
          { id: 8, name: 'Table 8', seats: 4, status: 'Available', guest: null },
          { id: 9, name: 'Table 9', seats: 8, status: 'Available', guest: null }
        ],
        '12:30 PM': [
          { id: 1, name: 'Table 1', seats: 2, status: 'Available', guest: null },
          { id: 2, name: 'Table 2', seats: 4, status: 'Booked', guest: { name: 'Vikram Rao', phone: '+91 98801 22334', party: 3, notes: 'Quick business lunch' } },
          { id: 3, name: 'Table 3', seats: 4, status: 'Available', guest: null },
          { id: 4, name: 'Table 4', seats: 2, status: 'Available', guest: null },
          { id: 5, name: 'Table 5', seats: 6, status: 'Available', guest: null },
          { id: 6, name: 'Table 6', seats: 4, status: 'Available', guest: null },
          { id: 7, name: 'Table 7', seats: 2, status: 'Available', guest: null },
          { id: 8, name: 'Table 8', seats: 4, status: 'Available', guest: null },
          { id: 9, name: 'Table 9', seats: 8, status: 'Booked', guest: { name: 'Meera Nair & Team', phone: '+91 97411 77889', party: 7, notes: 'Corporate thali' } }
        ],
        '02:00 PM': [
          { id: 1, name: 'Table 1', seats: 2, status: 'Available', guest: null },
          { id: 2, name: 'Table 2', seats: 4, status: 'Available', guest: null },
          { id: 3, name: 'Table 3', seats: 4, status: 'Available', guest: null },
          { id: 4, name: 'Table 4', seats: 2, status: 'Available', guest: null },
          { id: 5, name: 'Table 5', seats: 6, status: 'Available', guest: null },
          { id: 6, name: 'Table 6', seats: 4, status: 'Available', guest: null },
          { id: 7, name: 'Table 7', seats: 2, status: 'Available', guest: null },
          { id: 8, name: 'Table 8', seats: 4, status: 'Available', guest: null },
          { id: 9, name: 'Table 9', seats: 8, status: 'Available', guest: null }
        ],
        '09:00 PM': [
          { id: 1, name: 'Table 1', seats: 2, status: 'Booked', guest: { name: 'Siddharth Joshi', phone: '+91 98440 55667', party: 2, notes: '' } },
          { id: 2, name: 'Table 2', seats: 4, status: 'Available', guest: null },
          { id: 3, name: 'Table 3', seats: 4, status: 'Available', guest: null },
          { id: 4, name: 'Table 4', seats: 2, status: 'Available', guest: null },
          { id: 5, name: 'Table 5', seats: 6, status: 'Booked', guest: { name: 'Priya Menon', phone: '+91 99802 33445', party: 6, notes: 'High chair required' } },
          { id: 6, name: 'Table 6', seats: 4, status: 'Available', guest: null },
          { id: 7, name: 'Table 7', seats: 2, status: 'Available', guest: null },
          { id: 8, name: 'Table 8', seats: 4, status: 'Available', guest: null },
          { id: 9, name: 'Table 9', seats: 8, status: 'Available', guest: null }
        ]
      },

      menuItems: [
        { id: 101, name: 'Smoked Paneer Tikka', category: 'Starters', price: 320, veg: true, available: true, prepTime: '18 min' },
        { id: 102, name: 'Byadagi Chilli Chicken', category: 'Starters', price: 360, veg: false, available: true, prepTime: '20 min' },
        { id: 103, name: 'Abhiruchi Royal Dum Biryani', category: 'Mains', price: 440, veg: false, available: true, prepTime: '25 min' },
        { id: 104, name: 'Dal Bukhara Slow-Simmered', category: 'Mains', price: 310, veg: true, available: true, prepTime: '15 min' },
        { id: 105, name: 'Malabar Parotta (2 pcs)', category: 'Breads', price: 110, veg: true, available: true, prepTime: '10 min' },
        { id: 106, name: 'Garlic Butter Naan', category: 'Breads', price: 95, veg: true, available: true, prepTime: '8 min' },
        { id: 107, name: 'Saffron Elaneer Payasam', category: 'Desserts', price: 180, veg: true, available: true, prepTime: '10 min' },
        { id: 108, name: 'Kokum Spiced Fizz', category: 'Beverages', price: 140, veg: true, available: false, prepTime: '5 min' }
      ],

      recipes: [
        {
          id: 1,
          name: 'Abhiruchi Royal Dum Biryani',
          category: 'Signature Mains',
          prepTime: '45 mins',
          cookTime: '35 mins',
          baseServings: 4,
          veg: false,
          allergens: 'Dairy, Nuts',
          ingredients: [
            { item: 'Aged Basmati Rice', qty: 600, unit: 'g' },
            { item: 'Marinated Chicken / Jackfruit', qty: 800, unit: 'g' },
            { item: 'Caramelized Birista Onions', qty: 200, unit: 'g' },
            { item: 'A2 Desi Ghee', qty: 80, unit: 'ml' },
            { item: 'Saffron Milk Infusion', qty: 60, unit: 'ml' },
            { item: 'House Garam Masala', qty: 18, unit: 'g' }
          ],
          steps: [
            'Soak aged basmati rice for 30 minutes; parboil to 70% doneness with whole green cardamom and bay leaf.',
            'Sear marinated protein in heavy-bottomed copper handi for 6 minutes until aromatic.',
            'Layer parboiled rice, birista onions, mint, ghee, and saffron milk; seal lid with dough.',
            'Cook on dum (low flame) for 22 minutes and rest 10 minutes before breaking the seal.'
          ]
        },
        {
          id: 2,
          name: 'Byadagi Chilli Chicken Roast',
          category: 'Starters',
          prepTime: '25 mins',
          cookTime: '18 mins',
          baseServings: 4,
          veg: false,
          allergens: 'None',
          ingredients: [
            { item: 'Boneless Chicken Thighs', qty: 650, unit: 'g' },
            { item: 'Byadagi Red Chilli Paste', qty: 75, unit: 'g' },
            { item: 'Fresh Curry Leaves', qty: 20, unit: 'g' },
            { item: 'Crushed Black Pepper', qty: 10, unit: 'g' },
            { item: 'Cold-Pressed Coconut Oil', qty: 45, unit: 'ml' }
          ],
          steps: [
            'Coat chicken pieces in Byadagi chilli paste, ginger-garlic, and lemon juice; rest 20 minutes.',
            'Flash-roast in cast-iron skillet over high heat with coconut oil and fresh curry leaves.',
            'Finish with freshly cracked Tellicherry black pepper and serve piping hot.'
          ]
        },
        {
          id: 3,
          name: 'Saffron Elaneer (Tender Coconut) Payasam',
          category: 'Desserts',
          prepTime: '15 mins',
          cookTime: '20 mins',
          baseServings: 4,
          veg: true,
          allergens: 'Dairy, Cashews',
          ingredients: [
            { item: 'Tender Coconut Pulp', qty: 300, unit: 'g' },
            { item: 'Reduced Full-Cream Milk', qty: 750, unit: 'ml' },
            { item: 'Tender Coconut Water', qty: 200, unit: 'ml' },
            { item: 'Condensed Milk', qty: 120, unit: 'g' },
            { item: 'Roasted Cashews & Raisins', qty: 40, unit: 'g' }
          ],
          steps: [
            'Simmer reduced milk and condensed milk for 12 minutes until velvety; cool to room temperature.',
            'Blend half the tender coconut pulp with coconut water into a smooth puree; chop the remaining pulp.',
            'Fold puree, chopped pulp, saffron strands, and ghee-roasted cashews into chilled milk.'
          ]
        }
      ],

      startups: [
        {
          id: 1,
          name: 'Deccan Harvest Farms',
          tag: 'Farm-to-Table Supply',
          status: 'Active Partner',
          desc: 'Direct morning delivery of heirloom grains, organic microgreens, and cold-pressed oils from local growers.',
          metric: '18% lower produce wastage'
        },
        {
          id: 2,
          name: 'MilletCraft Artisans',
          tag: 'Culinary Pop-Up',
          status: 'Weekend Showcase',
          desc: 'Co-curated Ragi & Jowar tasting menu hosted every Saturday evening at Abhiruchi Courtyard.',
          metric: '94% guest satisfaction'
        },
        {
          id: 3,
          name: 'ZeroWaste BioPack',
          tag: 'Sustainable Packaging',
          status: 'Onboarding',
          desc: 'Compostable areca-leaf & bagasse takeaway containers for premium catering and delivery orders.',
          metric: '100% plastic-free'
        }
      ],

      activeOrders: [
        {
          id: 'ORD-401',
          tableName: 'Table 3',
          guestName: 'Rohan Kulkarni',
          status: 'Preparing',
          openedAt: '07:35 PM',
          items: [
            { menuId: 101, name: 'Smoked Paneer Tikka', price: 320, qty: 2 },
            { menuId: 104, name: 'Dal Bukhara Slow-Simmered', price: 310, qty: 1 },
            { menuId: 106, name: 'Garlic Butter Naan', price: 95, qty: 4 }
          ]
        },
        {
          id: 'ORD-402',
          tableName: 'Table 7',
          guestName: 'Ananya Sharma',
          status: 'Ready for Bill',
          openedAt: '07:10 PM',
          items: [
            { menuId: 103, name: 'Abhiruchi Royal Dum Biryani', price: 440, qty: 2 },
            { menuId: 107, name: 'Saffron Elaneer Payasam', price: 180, qty: 2 }
          ]
        }
      ],

      invoices: [
        {
          id: 'INV-1089',
          tableName: 'Table 5',
          guestName: 'Karthik Hegde',
          method: 'UPI / QR',
          subtotal: 1840,
          gst: 92,
          discount: 0,
          total: 1932,
          status: 'Paid',
          time: '06:45 PM'
        },
        {
          id: 'INV-1088',
          tableName: 'Table 2',
          guestName: 'Neha Deshpande',
          method: 'Card',
          subtotal: 1120,
          gst: 56,
          discount: 100,
          total: 1076,
          status: 'Paid',
          time: '05:50 PM'
        }
      ]
    };

    // --- UTILITIES ---
    function formatINR(amount) {
      return '₹' + Number(amount).toLocaleString('en-IN');
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.add('show');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => el.classList.remove('show'), 2800);
    }

    function toggleSidebar() {
      document.getElementById('sidebar').classList.toggle('open');
    }

    function openModal(html) {
      document.getElementById('modalBody').innerHTML = html;
      document.getElementById('modalBackdrop').classList.add('open');
    }

    function closeModal() {
      document.getElementById('modalBackdrop').classList.remove('open');
    }

    function closeModalOnBackdrop(e) {
      if (e.target.id === 'modalBackdrop') closeModal();
    }

    function switchTab(tab) {
      state.activeTab = tab;
      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tab === tab);
      });
      document.getElementById('sidebar').classList.remove('open');
      render();
    }

    document.querySelectorAll('.nav-btn').forEach(btn => {
      btn.addEventListener('click', () => switchTab(btn.dataset.tab));
    });

    function updateTopBadges() {
      const tables = state.tablesBySlot[state.selectedSlot] || [];
      const availableCount = tables.filter(t => t.status === 'Available').length;
      document.getElementById('liveClock').textContent = `Slot • ${state.selectedSlot}`;
      document.getElementById('topAvailabilityChip').textContent = `${availableCount} / ${tables.length} Tables Open`;
      document.getElementById('dineInBadge').textContent = state.activeOrders.length;
      document.getElementById('pendingBillsCount').textContent = state.activeOrders.length;
    }

    // --- RENDER ROUTER ---
    function render() {
      updateTopBadges();
      const container = document.getElementById('appContent');
      switch (state.activeTab) {
        case 'home':
          container.innerHTML = renderHome();
          break;
        case 'menu':
          container.innerHTML = renderMenu();
          break;
        case 'recipe':
          container.innerHTML = renderRecipes();
          break;
        case 'startups':
          container.innerHTML = renderStartups();
          break;
        case 'booking':
          container.innerHTML = renderTableBooking();
          break;
        case 'dinein':
          container.innerHTML = renderDineIn();
          break;
        case 'bills':
          container.innerHTML = renderBills();
          break;
      }
    }

    // --- 1. TABLE SLOTS & BOOKING VIEW (Reference Layout) ---
    function renderTableBooking() {
      const tables = state.tablesBySlot[state.selectedSlot] || [];
      const filtered = tables.filter(t => {
        if (state.tableFilter === 'available') return t.status === 'Available';
        if (state.tableFilter === 'booked') return t.status === 'Booked';
        return true;
      });

      const slotButtons = state.timeSlots.map(slot => `
        <button class="pill-filter ${state.selectedSlot === slot ? 'active' : ''}" onclick="selectSlot('${slot}')">
          ${slot}
        </button>
      `).join('');

      const cardsHtml = filtered.map(table => {
        const isBooked = table.status === 'Booked';
        const dots = Array.from({ length: table.seats }).map(() => `<span class="seat-dot"></span>`).join('');
        return `
          <div class="table-card ${isBooked ? 'booked' : ''}" onclick="handleTableClick(${table.id})">
            <div class="table-card-top">
              <span class="table-name">${table.name}</span>
              <span class="table-status ${isBooked ? 'booked' : 'available'}">${table.status}</span>
            </div>
            <div class="seat-dots">${dots}</div>
            <div style="display:flex; justify-content:space-between; align-items:center;">
              <span class="table-seats-label">No. of seats: ${table.seats}</span>
              ${isBooked && table.guest ? `<span style="font-size:12px; color:var(--text-secondary); font-weight:600;">${table.guest.name}</span>` : ''}
            </div>
          </div>
        `;
      }).join('');

      return `
        <div class="page-header">
          <div>
            <h1 class="page-title">Table Slots</h1>
            <p class="page-subtitle">Click any available table to reserve a slot, or click a booked table to check guests in.</p>
          </div>
          <div style="display:flex; gap:8px; flex-wrap:wrap;">
            ${slotButtons}
          </div>
        </div>

        <div class="filter-bar">
          <button class="pill-filter ${state.tableFilter === 'all' ? 'active' : ''}" onclick="setTableFilter('all')">All Tables (${tables.length})</button>
          <button class="pill-filter ${state.tableFilter === 'available' ? 'active' : ''}" onclick="setTableFilter('available')">Available (${tables.filter(t => t.status === 'Available').length})</button>
          <button class="pill-filter ${state.tableFilter === 'booked' ? 'active' : ''}" onclick="setTableFilter('booked')">Booked (${tables.filter(t => t.status === 'Booked').length})</button>
        </div>

        <div class="table-grid">
          ${cardsHtml}
        </div>
      `;
    }

    function selectSlot(slot) {
      state.selectedSlot = slot;
      render();
    }

    function setTableFilter(filter) {
      state.tableFilter = filter;
      render();
    }

    function handleTableClick(tableId) {
      const table = state.tablesBySlot[state.selectedSlot].find(t => t.id === tableId);
      if (!table) return;

      if (table.status === 'Available') {
        openModal(`
          <div class="modal-header">
            <h2 class="serif">Reserve ${table.name}</h2>
            <button class="close-btn" onclick="closeModal()">&times;</button>
          </div>
          <p style="font-size:13.5px; color:var(--text-secondary); margin-bottom:16px;">
            Slot: <strong>${state.selectedSlot}</strong> &bull; Capacity: <strong>${table.seats} Seats</strong>
          </p>
          <form onsubmit="confirmBooking(event, ${table.id})">
            <div class="form-group">
              <label class="form-label">Guest Full Name</label>
              <input class="form-control" id="bookGuestName" required placeholder="e.g., Aarav Patel" />
            </div>
            <div class="grid-2">
              <div class="form-group">
                <label class="form-label">Phone Number</label>
                <input class="form-control" id="bookGuestPhone" required placeholder="+91 98450 00000" />
              </div>
              <div class="form-group">
                <label class="form-label">Party Size (Max ${table.seats})</label>
                <input class="form-control" id="bookPartySize" type="number" min="1" max="${table.seats}" value="${table.seats}" required />
              </div>
            </div>
            <div class="form-group">
              <label class="form-label">Special Notes / Dietary Preference</label>
              <input class="form-control" id="bookNotes" placeholder="Window seat, birthday, high chair..." />
            </div>
            <div style="display:flex; justify-content:flex-end; gap:10px; margin-top:20px;">
              <button type="button" class="btn btn-outline" onclick="closeModal()">Cancel</button>
              <button type="submit" class="btn btn-primary">Confirm Slot Booking</button>
            </div>
          </form>
        `);
      } else {
        openModal(`
          <div class="modal-header">
            <h2 class="serif">${table.name} — Reserved</h2>
            <button class="close-btn" onclick="closeModal()">&times;</button>
          </div>
          <div class="card" style="margin-bottom:18px;">
            <p><strong>Guest:</strong> ${table.guest?.name || 'Walk-in Guest'}</p>
            <p style="margin-top:6px;"><strong>Contact:</strong> ${table.guest?.phone || 'N/A'}</p>
            <p style="margin-top:6px;"><strong>Party Size:</strong> ${table.guest?.party || table.seats} Guests (${state.selectedSlot})</p>
            ${table.guest?.notes ? `<p style="margin-top:6px;"><strong>Notes:</strong> ${table.guest.notes}</p>` : ''}
          </div>
          <div style="display:flex; justify-content:space-between; gap:10px; flex-wrap:wrap;">
            <button class="btn btn-outline" onclick="cancelBooking(${table.id})">Cancel Booking</button>
            <button class="btn btn-primary" onclick="checkInToDineIn(${table.id})">Check In &amp; Open Dine-In Order</button>
          </div>
        `);
      }
    }

    function openQuickBookingModal() {
      const avail = state.tablesBySlot[state.selectedSlot].filter(t => t.status === 'Available');
      if (!avail.length) {
        showToast('All tables are currently booked for ' + state.selectedSlot);
        return;
      }
      handleTableClick(avail[0].id);
    }

    function confirmBooking(e, tableId) {
      e.preventDefault();
      const table = state.tablesBySlot[state.selectedSlot].find(t => t.id === tableId);
      table.status = 'Booked';
      table.guest = {
        name: document.getElementById('bookGuestName').value.trim(),
        phone: document.getElementById('bookGuestPhone').value.trim(),
        party: Number(document.getElementById('bookPartySize').value),
        notes: document.getElementById('bookNotes').value.trim()
      };
      closeModal();
      render();
      showToast(`${table.name} booked for ${table.guest.name} (${state.selectedSlot})`);
    }

    function cancelBooking(tableId) {
      const table = state.tablesBySlot[state.selectedSlot].find(t => t.id === tableId);
      table.status = 'Available';
      table.guest = null;
      closeModal();
      render();
      showToast(`${table.name} is now Available`);
    }

    function checkInToDineIn(tableId) {
      const table = state.tablesBySlot[state.selectedSlot].find(t => t.id === tableId);
      const exists = state.activeOrders.find(o => o.tableName === table.name);
      if (!exists) {
        state.activeOrders.push({
          id: 'ORD-' + Math.floor(403 + Math.random() * 90),
          tableName: table.name,
          guestName: table.guest?.name || 'Guest',
          status: 'Preparing',
          openedAt: state.selectedSlot,
          items: [
            { menuId: 101, name: 'Smoked Paneer Tikka', price: 320, qty: 1 }
          ]
        });
      }
      closeModal();
      switchTab('dinein');
      showToast(`Checked in ${table.name} to active Dine-In`);
    }

    // --- 2. RECIPES VIEW (With Live Batch Scaler) ---
    function renderRecipes() {
      const filtered = state.recipes.filter(r =>
        r.name.toLowerCase().includes(state.recipeSearch.toLowerCase()) ||
        r.category.toLowerCase().includes(state.recipeSearch.toLowerCase())
      );

      const selected = filtered.find(r => r.id === state.selectedRecipeId) || filtered[0] || state.recipes[0];
      const scaleFactor = state.recipeScale / selected.baseServings;

      const listHtml = filtered.map(r => `
        <div class="card" style="cursor:pointer; margin-bottom:14px; background:${r.id === selected.id ? '#EFE8DC' : 'var(--card-bg)'};" onclick="selectRecipe(${r.id})">
          <div style="display:flex; justify-content:space-between; align-items:center;">
            <strong><span class="${r.veg ? 'veg-dot' : 'nonveg-dot'}"></span>${r.name}</strong>
            <span style="font-size:12px; color:var(--text-secondary);">${r.cookTime}</span>
          </div>
          <p style="font-size:12.5px; color:var(--text-secondary); margin-top:6px;">
            ${r.category} &bull; Base Yield: ${r.baseServings} portions
          </p>
        </div>
      `).join('');

      const ingredientsHtml = selected.ingredients.map(ing => {
        const scaledQty = Math.round(ing.qty * scaleFactor * 10) / 10;
        return `
          <tr>
            <td>${ing.item}</td>
            <td style="font-weight:700; color:var(--accent-rust);">${scaledQty} ${ing.unit}</td>
          </tr>
        `;
      }).join('');

      const stepsHtml = selected.steps.map((s, idx) => `
        <li style="margin-bottom:10px; line-height:1.5; font-size:14px;">
          <strong>Step ${idx + 1}:</strong> ${s}
        </li>
      `).join('');

      return `
        <div class="page-header">
          <div>
            <h1 class="page-title">Kitchen Recipes</h1>
            <p class="page-subtitle">Standardized culinary SOPs with live batch scaling for kitchen prep.</p>
          </div>
          <button class="btn btn-primary" onclick="openNewRecipeModal()">+ Add Kitchen Recipe</button>
        </div>

        <div class="grid-2" style="grid-template-columns: 1fr 1.55fr; align-items:start;">
          <div>
            <div class="form-group">
              <input class="form-control" placeholder="Search recipes or category..." value="${state.recipeSearch}" oninput="searchRecipes(this.value)" />
            </div>
            ${listHtml}
          </div>

          <div class="card">
            <div style="display:flex; justify-content:space-between; align-items:flex-start; gap:12px; flex-wrap:wrap; margin-bottom:16px;">
              <div>
                <h2 class="serif" style="font-size:26px;">${selected.name}</h2>
                <p style="font-size:13px; color:var(--text-secondary); margin-top:4px;">
                  Prep: ${selected.prepTime} &bull; Cook: ${selected.cookTime} &bull; Allergens: ${selected.allergens}
                </p>
              </div>
              <div>
                <span style="font-size:12px; font-weight:600; display:block; margin-bottom:6px;">Scale Portions:</span>
                <div style="display:flex; gap:6px;">
                  ${[4, 8, 16, 40].map(portions => `
                    <button class="pill-filter ${state.recipeScale === portions ? 'active' : ''}" onclick="setRecipeScale(${portions})">
                      ${portions} pax (${portions / 4}x)
                    </button>
                  `).join('')}
                </div>
              </div>
            </div>

            <h3 class="serif" style="font-size:18px; margin-bottom:10px;">Scaled Ingredients (${state.recipeScale} Portions)</h3>
            <table class="data-table" style="margin-bottom:20px;">
              <thead>
                <tr><th>Ingredient</th><th>Required Quantity</th></tr>
              </thead>
              <tbody>${ingredientsHtml}</tbody>
            </table>

            <h3 class="serif" style="font-size:18px; margin-bottom:10px;">Preparation Method</h3>
            <ol style="padding-left:20px;">${stepsHtml}</ol>
          </div>
        </div>
      `;
    }

    function selectRecipe(id) {
      state.selectedRecipeId = id;
      state.recipeScale = 4;
      render();
    }

    function searchRecipes(val) {
      state.recipeSearch = val;
      render();
    }

    function setRecipeScale(portions) {
      state.recipeScale = portions;
      render();
    }

    function openNewRecipeModal() {
      openModal(`
        <div class="modal-header">
          <h2 class="serif">Add New Kitchen Recipe</h2>
          <button class="close-btn" onclick="closeModal()">&times;</button>
        </div>
        <form onsubmit="saveNewRecipe(event)">
          <div class="form-group">
            <label class="form-label">Dish Name</label>
            <input class="form-control" id="recName" required placeholder="e.g., Mangalore Ghee Roast" />
          </div>
          <div class="grid-2">
            <div class="form-group">
              <label class="form-label">Category</label>
              <input class="form-control" id="recCat" value="Mains" required />
            </div>
            <div class="form-group">
              <label class="form-label">Cook Time</label>
              <input class="form-control" id="recTime" value="25 mins" required />
            </div>
          </div>
          <div class="form-group">
            <label class="form-label">Primary Ingredient &amp; Qty (for 4 pax)</label>
            <input class="form-control" id="recIng" required placeholder="e.g., Paneer Cubes - 500g" />
          </div>
          <div class="form-group">
            <label class="form-label">Key Preparation Step</label>
            <textarea class="form-control" id="recStep" rows="3" required placeholder="Roast whole spices, grind smooth paste, simmer for 12 minutes..."></textarea>
          </div>
          <div style="display:flex; justify-content:flex-end; gap:10px;">
            <button type="button" class="btn btn-outline" onclick="closeModal()">Cancel</button>
            <button type="submit" class="btn btn-primary">Save Recipe</button>
          </div>
        </form>
      `);
    }

    function saveNewRecipe(e) {
      e.preventDefault();
      const rawIng = document.getElementById('recIng').value.split('-');
      const newId = Date.now();
      state.recipes.unshift({
        id: newId,
        name: document.getElementById('recName').value.trim(),
        category: document.getElementById('recCat').value.trim(),
        prepTime: '15 mins',
        cookTime: document.getElementById('recTime').value.trim(),
        baseServings: 4,
        veg: true,
        allergens: 'Dairy',
        ingredients: [
          { item: rawIng[0].trim(), qty: parseFloat(rawIng[1]) || 400, unit: 'g' },
          { item: 'Abhiruchi Signature Spice Blend', qty: 25, unit: 'g' }
        ],
        steps: [document.getElementById('recStep').value.trim()]
      });
      state.selectedRecipeId = newId;
      closeModal();
      render();
      showToast('New recipe saved to Kitchen SOPs');
    }

    // --- 3. MENU VIEW ---
    function renderMenu() {
      const categories = ['All', 'Starters', 'Mains', 'Breads', 'Desserts', 'Beverages'];
      const filtered = state.menuItems.filter(m => state.menuCategory === 'All' || m.category === state.menuCategory);

      return `
        <div class="page-header">
          <div>
            <h1 class="page-title">Restaurant Menu</h1>
            <p class="page-subtitle">Manage live dish pricing, preparation times, and stock availability.</p>
          </div>
        </div>

        <div class="filter-bar">
          ${categories.map(cat => `
            <button class="pill-filter ${state.menuCategory === cat ? 'active' : ''}" onclick="setMenuCategory('${cat}')">${cat}</button>
          `).join('')}
        </div>

        <div class="grid-3">
          ${filtered.map(item => `
            <div class="card" style="opacity:${item.available ? '1' : '0.65'};">
              <div style="display:flex; justify-content:space-between; align-items:flex-start; gap:8px;">
                <div>
                  <span style="font-size:11.5px; font-weight:600; color:var(--text-secondary);">${item.category}</span>
                  <h3 style="font-family:'Inter',sans-serif; font-size:16px; font-weight:700; margin-top:4px;">
                    <span class="${item.veg ? 'veg-dot' : 'nonveg-dot'}"></span>${item.name}
                  </h3>
                </div>
                <strong style="font-size:16px; color:var(--accent-rust);">${formatINR(item.price)}</strong>
              </div>
              <div style="display:flex; justify-content:space-between; align-items:center; margin-top:18px; padding-top:12px; border-top:1px solid var(--border-subtle);">
                <span style="font-size:12.5px; color:var(--text-secondary);">Prep: ${item.prepTime}</span>
                <button class="btn btn-sm ${item.available ? 'btn-outline' : 'btn-primary'}" onclick="toggleMenuAvailability(${item.id})">
                  ${item.available ? 'In Stock' : 'Sold Out'}
                </button>
              </div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function setMenuCategory(cat) {
      state.menuCategory = cat;
      render();
    }

    function toggleMenuAvailability(id) {
      const item = state.menuItems.find(m => m.id === id);
      item.available = !item.available;
      render();
      showToast(`${item.name} marked as ${item.available ? 'In Stock' : 'Sold Out'}`);
    }

    // --- 4. DINE-IN ORDERS VIEW ---
    function renderDineIn() {
      if (!state.activeOrders.length) {
        return `
          <div class="page-header">
            <div>
              <h1 class="page-title">Dine-In Floor</h1>
              <p class="page-subtitle">No active dine-in orders at the moment. Check in a table from Table Slots.</p>
            </div>
            <button class="btn btn-primary" onclick="switchTab('booking')">Go to Table Slots</button>
          </div>
        `;
      }

      const cards = state.activeOrders.map(order => {
        const subtotal = order.items.reduce((sum, i) => sum + i.price * i.qty, 0);
        return `
          <div class="card">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
              <div>
                <h2 class="serif" style="font-size:22px;">${order.tableName}</h2>
                <span style="font-size:12.5px; color:var(--text-secondary);">${order.id} &bull; ${order.guestName} &bull; Seated ${order.openedAt}</span>
              </div>
              <span class="badge-chip" style="background:#EFE8DC; color:var(--text-primary);">${order.status}</span>
            </div>

            <table class="data-table" style="margin-bottom:14px;">
              <thead>
                <tr><th>Dish</th><th>Qty</th><th>Amount</th></tr>
              </thead>
              <tbody>
                ${order.items.map(it => `
                  <tr>
                    <td>${it.name}</td>
                    <td>
                      <button class="btn btn-sm btn-outline" style="padding:2px 8px;" onclick="updateOrderQty('${order.id}', ${it.menuId}, -1)">-</button>
                      <span style="margin:0 8px; font-weight:600;">${it.qty}</span>
                      <button class="btn btn-sm btn-outline" style="padding:2px 8px;" onclick="updateOrderQty('${order.id}', ${it.menuId}, 1)">+</button>
                    </td>
                    <td>${formatINR(it.price * it.qty)}</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>

            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px;">
              <div>
                <span style="font-size:12.5px; color:var(--text-secondary);">Running Subtotal:</span>
                <strong style="font-size:18px; margin-left:6px;">${formatINR(subtotal)}</strong>
              </div>
              <div style="display:flex; gap:8px;">
                <button class="btn btn-outline btn-sm" onclick="openAddDishModal('${order.id}')">+ Add Dish</button>
                <button class="btn btn-primary btn-sm" onclick="openSettleBillModal('${order.id}')">Generate &amp; Pay Bill</button>
              </div>
            </div>
          </div>
        `;
      }).join('');

      return `
        <div class="page-header">
          <div>
            <h1 class="page-title">Dine-In Orders</h1>
            <p class="page-subtitle">Live Kitchen Order Tickets (KOT), table item updates, and instant checkout.</p>
          </div>
        </div>
        <div class="grid-2">${cards}</div>
      `;
    }

    function updateOrderQty(orderId, menuId, delta) {
      const order = state.activeOrders.find(o => o.id === orderId);
      const item = order.items.find(i => i.menuId === menuId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        order.items = order.items.filter(i => i.menuId !== menuId);
      }
      render();
    }

    function openAddDishModal(orderId) {
      const availableDishes = state.menuItems.filter(m => m.available);
      openModal(`
        <div class="modal-header">
          <h2 class="serif">Add Item to Order (${orderId})</h2>
          <button class="close-btn" onclick="closeModal()">&times;</button>
        </div>
        <form onsubmit="submitAddDish(event, '${orderId}')">
          <div class="form-group">
            <label class="form-label">Select Menu Dish</label>
            <select class="form-control" id="addDishSelect">
              ${availableDishes.map(d => `<option value="${d.id}">${d.name} — ${formatINR(d.price)}</option>`).join('')}
            </select>
          </div>
          <div class="form-group">
            <label class="form-label">Quantity</label>
            <input class="form-control" id="addDishQty" type="number" min="1" max="20" value="1" required />
          </div>
          <div style="display:flex; justify-content:flex-end; gap:10px;">
            <button type="button" class="btn btn-outline" onclick="closeModal()">Cancel</button>
            <button type="submit" class="btn btn-primary">Send KOT</button>
          </div>
        </form>
      `);
    }

    function submitAddDish(e, orderId) {
      e.preventDefault();
      const order = state.activeOrders.find(o => o.id === orderId);
      const dishId = Number(document.getElementById('addDishSelect').value);
      const qty = Number(document.getElementById('addDishQty').value);
      const dish = state.menuItems.find(m => m.id === dishId);

      const existing = order.items.find(i => i.menuId === dishId);
      if (existing) {
        existing.qty += qty;
      } else {
        order.items.push({ menuId: dish.id, name: dish.name, price: dish.price, qty });
      }
      closeModal();
      render();
      showToast(`Added ${qty}x ${dish.name} to ${order.tableName}`);
    }

    // --- 5. BILL PAYMENTS & RECEIPTS VIEW ---
    function renderBills() {
      const pendingHtml = state.activeOrders.map(order => {
        const sub = order.items.reduce((s, i) => s + i.price * i.qty, 0);
        const gst = Math.round(sub * 0.05);
        return `
          <div class="card" style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:12px;">
            <div>
              <strong>${order.tableName}</strong> &bull; ${order.guestName} (${order.id})
              <div style="font-size:13px; color:var(--text-secondary); margin-top:4px;">
                ${order.items.length} items &bull; Subtotal ${formatINR(sub)} + 5% GST (${formatINR(gst)})
              </div>
            </div>
            <div style="display:flex; align-items:center; gap:14px;">
              <strong style="font-size:19px;">${formatINR(sub + gst)}</strong>
              <button class="btn btn-primary btn-sm" onclick="openSettleBillModal('${order.id}')">Collect Payment</button>
            </div>
          </div>
        `;
      }).join('');

      const historyRows = state.invoices.map(inv => `
        <tr>
          <td><strong>${inv.id}</strong></td>
          <td>${inv.tableName} (${inv.guestName})</td>
          <td>${inv.method}</td>
          <td>${formatINR(inv.total)}</td>
          <td><span style="color:var(--status-green); font-weight:600;">${inv.status}</span></td>
          <td>${inv.time}</td>
          <td><button class="btn btn-sm btn-outline" onclick="viewReceipt('${inv.id}')">Receipt</button></td>
        </tr>
      `).join('');

      return `
        <div class="page-header">
          <div>
            <h1 class="page-title">Bills &amp; Payments</h1>
            <p class="page-subtitle">Settle active table checks via UPI, Card, Cash, or Split Bill and audit settled receipts.</p>
          </div>
        </div>

        <h3 class="serif" style="font-size:21px; margin-bottom:12px;">Open Table Bills (${state.activeOrders.length})</h3>
        <div style="display:flex; flex-direction:column; gap:12px; margin-bottom:30px;">
          ${pendingHtml || '<p style="color:var(--text-secondary);">All active table bills have been settled.</p>'}
        </div>

        <h3 class="serif" style="font-size:21px; margin-bottom:12px;">Settled Payment Ledger</h3>
        <div style="overflow-x:auto;">
          <table class="data-table">
            <thead>
              <tr>
                <th>Invoice</th>
                <th>Table / Guest</th>
                <th>Payment Mode</th>
                <th>Grand Total</th>
                <th>Status</th>
                <th>Time</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody>${historyRows}</tbody>
          </table>
        </div>
      `;
    }

    function openSettleBillModal(orderId) {
      const order = state.activeOrders.find(o => o.id === orderId);
      if (!order) return;
      const subtotal = order.items.reduce((s, i) => s + i.price * i.qty, 0);
      const gst = Math.round(subtotal * 0.05);

      openModal(`
        <div class="modal-header">
          <h2 class="serif">Settle Bill — ${order.tableName}</h2>
          <button class="close-btn" onclick="closeModal()">&times;</button>
        </div>
        <p style="font-size:13px; color:var(--text-secondary); margin-bottom:14px;">
          Guest: <strong>${order.guestName}</strong> &bull; Order ${order.id}
        </p>

        <div class="card" style="margin-bottom:16px;">
          ${order.items.map(i => `
            <div style="display:flex; justify-content:space-between; font-size:13.5px; margin-bottom:6px;">
              <span>${i.qty} &times; ${i.name}</span>
              <span>${formatINR(i.price * i.qty)}</span>
            </div>
          `).join('')}
          <hr style="border:none; border-top:1px solid var(--border-subtle); margin:10px 0;" />
          <div style="display:flex; justify-content:space-between; font-size:13.5px;">
            <span>Subtotal</span><span>${formatINR(subtotal)}</span>
          </div>
          <div style="display:flex; justify-content:space-between; font-size:13.5px; margin-top:4px;">
            <span>GST (5%)</span><span>${formatINR(gst)}</span>
          </div>
          <div style="display:flex; justify-content:space-between; font-size:18px; font-weight:700; margin-top:10px; color:var(--accent-rust);">
            <span>Grand Total</span><span id="modalGrandTotal">${formatINR(subtotal + gst)}</span>
          </div>
        </div>

        <form onsubmit="completePayment(event, '${order.id}', ${subtotal}, ${gst})">
          <div class="grid-2">
            <div class="form-group">
              <label class="form-label">Discount (₹)</label>
              <input class="form-control" id="billDiscount" type="number" min="0" max="${subtotal}" value="0" oninput="recalcModalTotal(${subtotal}, ${gst})" />
            </div>
            <div class="form-group">
              <label class="form-label">Payment Method</label>
              <select class="form-control" id="billMethod">
                <option value="UPI / QR">UPI / QR Scan</option>
                <option value="Card">Credit / Debit Card</option>
                <option value="Cash">Cash</option>
                <option value="Split Bill (2 Ways)">Split Bill (2 Ways)</option>
              </select>
            </div>
          </div>
          <div style="display:flex; justify-content:flex-end; gap:10px; margin-top:16px;">
            <button type="button" class="btn btn-outline" onclick="closeModal()">Cancel</button>
            <button type="submit" class="btn btn-primary">Confirm Payment &amp; Free Table</button>
          </div>
        </form>
      `);
    }

    function recalcModalTotal(subtotal, gst) {
      const disc = Number(document.getElementById('billDiscount').value) || 0;
      const finalAmt = Math.max(0, subtotal + gst - disc);
      document.getElementById('modalGrandTotal').textContent = formatINR(finalAmt);
    }

    function completePayment(e, orderId, subtotal, gst) {
      e.preventDefault();
      const order = state.activeOrders.find(o => o.id === orderId);
      const discount = Number(document.getElementById('billDiscount').value) || 0;
      const method = document.getElementById('billMethod').value;
      const total = Math.max(0, subtotal + gst - discount);
      const invId = 'INV-' + Math.floor(1090 + Math.random() * 90);

      state.invoices.unshift({
        id: invId,
        tableName: order.tableName,
        guestName: order.guestName,
        method,
        subtotal,
        gst,
        discount,
        total,
        status: 'Paid',
        time: 'Just now'
      });

      // Free the table in current slot
      const table = state.tablesBySlot[state.selectedSlot].find(t => t.name === order.tableName);
      if (table) {
        table.status = 'Available';
        table.guest = null;
      }

      state.activeOrders = state.activeOrders.filter(o => o.id !== orderId);
      closeModal();
      switchTab('bills');
      showToast(`Payment of ${formatINR(total)} received (${invId})`);
    }

    function viewReceipt(invId) {
      const inv = state.invoices.find(i => i.id === invId);
      if (!inv) return;
      openModal(`
        <div class="modal-header">
          <h2 class="serif">Abhiruchi Tax Invoice</h2>
          <button class="close-btn" onclick="closeModal()">&times;</button>
        </div>
        <div class="card" style="text-align:center; margin-bottom:16px;">
          <div class="brand-badge" style="margin:0 auto 8px;">A</div>
          <h3 class="serif" style="font-size:22px;">Abhiruchi Fine Dining &amp; Stay</h3>
          <p style="font-size:12.5px; color:var(--text-secondary);">Invoice ${inv.id} &bull; ${inv.tableName} &bull; ${inv.time}</p>
          <hr style="border:none; border-top:1px dashed var(--border-dark); margin:14px 0;" />
          <div style="text-align:left; font-size:13.5px;">
            <p><strong>Guest:</strong> ${inv.guestName}</p>
            <p style="margin-top:4px;"><strong>Payment Mode:</strong> ${inv.method}</p>
            <p style="margin-top:4px;"><strong>Subtotal:</strong> ${formatINR(inv.subtotal)}</p>
            <p style="margin-top:4px;"><strong>GST (5%):</strong> ${formatINR(inv.gst)}</p>
            ${inv.discount ? `<p style="margin-top:4px;"><strong>Discount:</strong> -${formatINR(inv.discount)}</p>` : ''}
            <p style="margin-top:10px; font-size:18px; color:var(--accent-rust);"><strong>Total Paid: ${formatINR(inv.total)}</strong></p>
          </div>
        </div>
        <div style="display:flex; justify-content:flex-end; gap:10px;" class="no-print">
          <button class="btn btn-outline" onclick="window.print()">Print Receipt</button>
          <button class="btn btn-primary" onclick="closeModal()">Done</button>
        </div>
      `);
    }

    // --- 6. HOME & START-UPS VIEWS ---
    function renderHome() {
      const tables = state.tablesBySlot[state.selectedSlot];
      const bookedCount = tables.filter(t => t.status === 'Booked').length;
      const revenue = state.invoices.reduce((s, i) => s + i.total, 0);

      return `
        <div class="page-header">
          <div>
            <h1 class="page-title">Welcome to Abhiruchi</h1>
            <p class="page-subtitle">Live floor occupancy, culinary operations, and daily billing summary.</p>
          </div>
        </div>

        <div class="grid-4">
          <div class="card">
            <div class="kpi-label">Tables Booked (${state.selectedSlot})</div>
            <div class="kpi-value">${bookedCount} / ${tables.length}</div>
          </div>
          <div class="card">
            <div class="kpi-label">Active Dine-In Checks</div>
            <div class="kpi-value">${state.activeOrders.length}</div>
          </div>
          <div class="card">
            <div class="kpi-label">Standardized Recipes</div>
            <div class="kpi-value">${state.recipes.length}</div>
          </div>
          <div class="card">
            <div class="kpi-label">Settled Revenue</div>
            <div class="kpi-value">${formatINR(revenue)}</div>
          </div>
        </div>

        <div class="grid-3">
          <div class="card">
            <h3 class="serif" style="font-size:20px; margin-bottom:8px;">Table Slots</h3>
            <p style="font-size:13.5px; color:var(--text-secondary); margin-bottom:16px;">Inspect seat availability across lunch and dinner service windows.</p>
            <button class="btn btn-primary btn-sm" onclick="switchTab('booking')">Open Table Slots</button>
          </div>
          <div class="card">
            <h3 class="serif" style="font-size:20px; margin-bottom:8px;">Kitchen Recipes</h3>
            <p style="font-size:13.5px; color:var(--text-secondary); margin-bottom:16px;">Scale batch ingredient quantities from 4 portions up to 40 pax banquets.</p>
            <button class="btn btn-outline btn-sm" onclick="switchTab('recipe')">View Recipes</button>
          </div>
          <div class="card">
            <h3 class="serif" style="font-size:20px; margin-bottom:8px;">Bills &amp; Payments</h3>
            <p style="font-size:13.5px; color:var(--text-secondary); margin-bottom:16px;">Generate GST invoices, apply discounts, and settle guest payments.</p>
            <button class="btn btn-outline btn-sm" onclick="switchTab('bills')">Open Billing</button>
          </div>
        </div>
      `;
    }

    function renderStartups() {
      return `
        <div class="page-header">
          <div>
            <h1 class="page-title">Culinary Start-ups</h1>
            <p class="page-subtitle">Local farm suppliers, weekend pop-up kitchens, and hospitality incubators.</p>
          </div>
        </div>
        <div class="grid-3">
          ${state.startups.map(s => `
            <div class="card">
              <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
                <span class="badge-chip">${s.tag}</span>
                <span style="font-size:12px; font-weight:600; color:var(--status-green);">${s.status}</span>
              </div>
              <h3 class="serif" style="font-size:21px; margin-bottom:8px;">${s.name}</h3>
              <p style="font-size:13.5px; color:var(--text-secondary); line-height:1.5; margin-bottom:14px;">${s.desc}</p>
              <div style="font-size:12.5px; font-weight:700; color:var(--accent-rust);">Impact: ${s.metric}</div>
            </div>
          `).join('')}
        </div>
      `;
    }

    // Initial render
    render();
  </script>
</body>
</html>
