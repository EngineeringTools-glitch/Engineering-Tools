// ── CALCULATOR SITE NAVIGATION ──
// Add new calculators to the right category. Every page auto-updates.
// To add a new category, just add a new object to the array.

const categories = [
  {
    name: '3D Printing',
    tools: [
      { href: '3d-print-cost-calculator.html', label: '3D Print Cost Calculator' },
    ]
  },
  {
    name: 'Fasteners',
    tools: [
      { href: 'bolt-torque-calculator.html', label: 'Bolt Torque Calculator' },
      { href: 'tap-drill-chart.html', label: 'Tap Drill Size Chart' },
      { href: 'thread-dimensions-calculator.html', label: 'Thread Dimensions Calculator' },
      { href: 'bolt-pattern-calculator.html', label: 'Bolt Pattern Calculator' },
    ]
  },
  {
    name: 'Structural',
    tools: [
      { href: 'beam-deflection-calculator.html', label: 'Beam Deflection Calculator' },
      { href: 'column-buckling-calculator.html', label: 'Column Buckling Calculator' },
      { href: 'moment-of-inertia-calculator.html', label: 'Moment of Inertia Calculator' },
      { href: 'torsion-calculator.html', label: 'Torsion / Shear Stress Calculator' },
      { href: 'weld-strength-calculator.html', label: 'Weld Strength Calculator' },
      { href: 'spring-rate-calculator.html', label: 'Spring Rate Calculator' },
    ]
  },
  {
    name: 'CNC / Machining',
    tools: [
      { href: 'cnc-feed-speed-calculator.html', label: 'CNC Feed & Speed Calculator' },
      { href: 'turning-speed-feed-calculator.html', label: 'Turning Speed & Feed Calculator' },
      { href: 'surface-finish-calculator.html', label: 'Surface Finish Calculator' },
      { href: 'drill-bit-size-chart.html', label: 'Drill Bit Size Chart' },
      { href: 'keyway-size-calculator.html', label: 'Keyway & Key Size Calculator' },
    ]
  },
  {
    name: 'Sheet Metal',
    tools: [
      { href: 'press-brake-tonnage-calculator.html', label: 'Press Brake Tonnage Calculator' },
      { href: 'bend-allowance-calculator.html', label: 'Bend Allowance Calculator' },
      { href: 'sheet-metal-weight-calculator.html', label: 'Sheet Metal Weight Calculator' },
      { href: 'tube-bending-calculator.html', label: 'Tube Bending Calculator' },
    ]
  },
  {
    name: 'Hydraulics & Pneumatics',
    tools: [
      { href: 'cylinder-force-calculator.html', label: 'Cylinder Force Calculator' },
      { href: 'pipe-flow-calculator.html', label: 'Pipe Flow Calculator' },
      { href: 'pump-calculator.html', label: 'Pump Head & Power Calculator' },
      { href: 'orifice-flow-calculator.html', label: 'Orifice Flow Calculator' },
      { href: 'reynolds-number-calculator.html', label: 'Reynolds Number Calculator' },
    ]
  },
  {
    name: 'Electrical',
    tools: [
      { href: 'wire-gauge-calculator.html', label: 'Wire Gauge Calculator' },
      { href: 'ohms-law-calculator.html', label: "Ohm's Law Calculator" },
      { href: 'resistor-color-code-calculator.html', label: 'Resistor Color Code Calculator' },
      { href: 'motor-sizing-calculator.html', label: 'Motor Sizing Calculator' },
      { href: 'led-resistor-calculator.html', label: 'LED Resistor Calculator' },
      { href: 'power-calculator.html', label: 'Power Calculator (W/A/V)' },
    ]
  },
  {
    name: 'Materials',
    tools: [
      { href: 'hardness-converter.html', label: 'Hardness Converter' },
      { href: 'metal-weight-calculator.html', label: 'Metal Weight Calculator' },
      { href: 'thermal-expansion-calculator.html', label: 'Thermal Expansion Calculator' },
      { href: 'surface-roughness-converter.html', label: 'Surface Roughness Converter' },
      { href: 'gauge-thickness-chart.html', label: 'Gauge Thickness Chart' },
      { href: 'material-properties-chart.html', label: 'Material Properties Chart' },
    ]
  },
  {
    name: 'GD&T / Tolerancing',
    tools: [
      { href: 'shaft-hole-fit-calculator.html', label: 'Shaft & Hole Fit Calculator' },
    ]
  },
  {
    name: 'Automotive',
    tools: [
      { href: 'gear-ratio-calculator.html', label: 'Gear Ratio Calculator' },
      { href: 'horsepower-torque-converter.html', label: 'HP / Torque Converter' },
      { href: 'tire-size-calculator.html', label: 'Tire Size Calculator' },
      { href: 'engine-displacement-calculator.html', label: 'Engine Displacement Calculator' },
      { href: 'compression-ratio-calculator.html', label: 'Compression Ratio Calculator' },
      { href: 'quarter-mile-calculator.html', label: 'Quarter Mile Calculator' },
    ]
  },
  {
    name: 'Heat Transfer',
    tools: [
      { href: 'heat-transfer-calculator.html', label: 'Heat Transfer Calculator' },
      { href: 'btu-calculator.html', label: 'BTU Calculator' },
      { href: 'ideal-gas-law-calculator.html', label: 'Ideal Gas Law Calculator' },
    ]
  },
  {
    name: 'General Mechanical',
    tools: [
      { href: 'pulley-belt-calculator.html', label: 'Pulley & Belt Calculator' },
      { href: 'bearing-life-calculator.html', label: 'Bearing Life (L10) Calculator' },
      { href: 'gear-sprocket-calculator.html', label: 'Gear & Sprocket Calculator' },
    ]
  },
];

(function() {
  const current = location.pathname.split('/').pop() || 'index.html';
  const isHome = current === 'index.html';

  // Filter to only categories that have live (uncommented) tools
  const liveCategories = categories.filter(c => c.tools.length > 0);

  // Build dropdown HTML
  const nav = document.createElement('nav');
  nav.className = 'site-nav';

  // Home link
  const homeLink = document.createElement('a');
  homeLink.href = 'index.html';
  homeLink.textContent = 'Home';
  homeLink.className = 'nav-home' + (isHome ? ' active' : '');
  nav.appendChild(homeLink);

  // Dropdown button
  const dropdown = document.createElement('div');
  dropdown.className = 'nav-dropdown';

  const btn = document.createElement('button');
  btn.className = 'nav-dropdown-btn';
  btn.innerHTML = 'Calculators <span class="arrow">▾</span>';
  dropdown.appendChild(btn);

  // Dropdown menu
  const menu = document.createElement('div');
  menu.className = 'nav-dropdown-menu';

  liveCategories.forEach(cat => {
    const catHeader = document.createElement('div');
    catHeader.className = 'nav-cat-header';
    catHeader.textContent = cat.name;
    menu.appendChild(catHeader);

    cat.tools.forEach(t => {
      const link = document.createElement('a');
      link.href = t.href;
      link.textContent = t.label;
      if (t.href === current) link.className = 'active';
      menu.appendChild(link);
    });
  });

  dropdown.appendChild(menu);
  nav.appendChild(dropdown);

  // Toggle dropdown
  btn.addEventListener('click', function(e) {
    e.stopPropagation();
    dropdown.classList.toggle('open');
  });

  // Close on outside click
  document.addEventListener('click', function() {
    dropdown.classList.remove('open');
  });

  // Insert nav
  const container = document.querySelector('.container');
  if (container) container.insertBefore(nav, container.firstChild);
})();
