# Shareholding-Scenarios
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pacific Infrastructure Fund - Investment Scenario Dashboard</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            min-height: 100vh;
            padding: 20px;
            color: #333;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(135deg, #2a5298 0%, #1e3c72 100%);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }
        
        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            font-weight: 300;
            letter-spacing: 2px;
        }
        
        .header .subtitle {
            font-size: 1.1em;
            opacity: 0.9;
            font-weight: 300;
        }
        
        .logo-container {
            position: absolute;
            top: 20px;
            right: 30px;
            width: 80px;
            height: 80px;
            background: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: #2a5298;
        }
        
        .calculation-mode {
            background: #f0f7ff;
            border: 1px solid #d0e7ff;
            border-radius: 10px;
            padding: 15px;
            margin: 20px;
            text-align: center;
        }
        
        .calculation-mode h3 {
            color: #2a5298;
            margin-bottom: 10px;
        }
        
        .mode-buttons {
            display: flex;
            gap: 10px;
            justify-content: center;
            flex-wrap: wrap;
        }
        
        .mode-btn {
            padding: 8px 16px;
            border: 2px solid #2a5298;
            background: white;
            color: #2a5298;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 0.9em;
        }
        
        .mode-btn.active {
            background: #2a5298;
            color: white;
        }
        
        .mode-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 10px rgba(42, 82, 152, 0.2);
        }
        
        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            padding: 0 30px 30px;
        }
        
        .input-section, .output-section {
            background: #f8f9fa;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
        }
        
        .section-title {
            font-size: 1.8em;
            color: #2a5298;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #e0e0e0;
        }
        
        .input-group {
            margin-bottom: 20px;
        }
        
        .input-group label {
            display: block;
            font-weight: 600;
            color: #555;
            margin-bottom: 8px;
            font-size: 0.95em;
        }
        
        .input-wrapper {
            position: relative;
            display: flex;
            align-items: center;
        }
        
        .input-wrapper input {
            width: 100%;
            padding: 12px 40px 12px 15px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1em;
            transition: all 0.3s;
            background: white;
        }
        
        .input-wrapper input:focus {
            outline: none;
            border-color: #2a5298;
            box-shadow: 0 0 0 3px rgba(42, 82, 152, 0.1);
        }
        
        .input-wrapper input.calculated {
            background-color: #f0f7ff;
            border-color: #b8d4f1;
        }
        
        .input-wrapper input.locked {
            background-color: #f5f5f5;
            color: #666;
            cursor: not-allowed;
        }
        
        .input-wrapper .unit {
            position: absolute;
            right: 15px;
            color: #888;
            font-weight: 500;
        }
        
        .lock-toggle {
            position: absolute;
            right: 40px;
            cursor: pointer;
            color: #666;
            font-size: 1.2em;
        }
        
        .lock-toggle:hover {
            color: #2a5298;
        }
        
        .result-card {
            background: white;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.08);
            border-left: 4px solid #2a5298;
        }
        
        .result-card h3 {
            color: #2a5298;
            margin-bottom: 15px;
            font-size: 1.3em;
        }
        
        .result-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 0;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .result-item:last-child {
            border-bottom: none;
        }
        
        .result-label {
            font-weight: 500;
            color: #666;
        }
        
        .result-value {
            font-weight: 700;
            color: #333;
            font-size: 1.1em;
        }
        
        .shareholding-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-top: 15px;
        }
        
        .share-item {
            background: #f0f7ff;
            padding: 15px;
            border-radius: 8px;
            text-align: center;
            border: 1px solid #d0e7ff;
        }
        
        .share-item .share-holder {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 5px;
        }
        
        .share-item .share-amount {
            font-size: 1.3em;
            font-weight: 700;
            color: #2a5298;
        }
        
        .warning {
            background: #fff3cd;
            border: 1px solid #ffeaa7;
            border-radius: 8px;
            padding: 15px;
            margin-top: 20px;
            color: #856404;
            display: none;
        }
        
        .warning.show {
            display: block;
        }
        
        .info-box {
            background: #e3f2fd;
            border: 1px solid #bbdefb;
            border-radius: 8px;
            padding: 15px;
            margin-top: 20px;
            color: #1565c0;
            font-size: 0.9em;
        }
        
        @media (max-width: 968px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            
            .header h1 {
                font-size: 2em;
            }
            
            .logo-container {
                width: 60px;
                height: 60px;
                font-size: 0.8em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>PACIFIC INFRASTRUCTURE FUND</h1>
            <p class="subtitle">Investment Scenario Dashboard</p>
            <div class="logo-container">PCG</div>
        </div>
        
        <div class="calculation-mode">
            <h3>Calculation Mode</h3>
            <div class="mode-buttons">
                <button class="mode-btn active" onclick="setMode('valuation')">Fix Valuations</button>
                <button class="mode-btn" onclick="setMode('investment')">Fix Investment Amount</button>
                <button class="mode-btn" onclick="setMode('ownership')">Fix Ownership %</button>
                <button class="mode-btn" onclick="setMode('flexible')">Flexible Mode</button>
            </div>
        </div>
        
        <div class="main-content">
            <div class="input-section">
                <h2 class="section-title">📊 Input Parameters</h2>
                
                <div class="input-group">
                    <label>Pre-Money Valuation</label>
                    <div class="input-wrapper">
                        <input type="number" id="preValuation" value="100" step="1" oninput="calculateScenario()">
                        <span class="lock-toggle" onclick="toggleLock('preValuation')">🔓</span>
                        <span class="unit">M</span>
                    </div>
                </div>
                
                <div class="input-group">
                    <label>Post-Money Valuation</label>
                    <div class="input-wrapper">
                        <input type="number" id="postValuation" value="125" step="1" oninput="calculateScenario()">
                        <span class="lock-toggle" onclick="toggleLock('postValuation')">🔓</span>
                        <span class="unit">M</span>
                    </div>
                </div>
                
                <div class="input-group">
                    <label>PCG Existing Shareholding (%)</label>
                    <div class="input-wrapper">
                        <input type="number" id="pcgExisting" value="40" min="0" max="100" step="1" oninput="calculateScenario()">
                        <span class="unit">%</span>
                    </div>
                </div>
                
                <div class="input-group">
                    <label>Target PCG Shareholding (%)</label>
                    <div class="input-wrapper">
                        <input type="number" id="pcgTarget" value="51" min="0" max="100" step="1" oninput="calculateScenario()">
                        <span class="lock-toggle" onclick="toggleLock('pcgTarget')">🔓</span>
                        <span class="unit">%</span>
                    </div>
                </div>
                
                <div class="input-group">
                    <label>Partnership Investment (NZ$)</label>
                    <div class="input-wrapper">
                        <input type="number" id="partnershipInvestment" value="25" step="0.1" oninput="calculateScenario()">
                        <span class="lock-toggle" onclick="toggleLock('partnershipInvestment')">🔓</span>
                        <span class="unit">M</span>
                    </div>
                </div>
                
                <div class="input-group">
                    <label>Partnership Target Shareholding (%)</label>
                    <div class="input-wrapper">
                        <input type="number" id="partnershipTarget" value="20" min="0" max="100" step="1" oninput="calculateScenario()">
                        <span class="lock-toggle" onclick="toggleLock('partnershipTarget')">🔓</span>
                        <span class="unit">%</span>
                    </div>
                </div>
                
                <div class="input-group">
                    <label>Total Class A Shares</label>
                    <div class="input-wrapper">
                        <input type="number" id="classAShares" value="1000000" step="1000" oninput="calculateScenario()">
                        <span class="unit"></span>
                    </div>
                </div>
                
                <div class="input-group">
                    <label>Total Class B Shares</label>
                    <div class="input-wrapper">
                        <input type="number" id="classBShares" value="200000" step="1000" oninput="calculateScenario()">
                        <span class="unit"></span>
                    </div>
                </div>
                
                <div id="warning" class="warning"></div>
                <div class="info-box">
                    💡 Click the lock icon (🔓/🔒) to fix a value. The system will calculate other values based on your locked parameters.
                </div>
            </div>
            
            <div class="output-section">
                <h2 class="section-title">📈 Results</h2>
                
                <div class="result-card">
                    <h3>Valuation Analysis</h3>
                    <div class="result-item">
                        <span class="result-label">Pre-Money Valuation:</span>
                        <span class="result-value" id="preMoneyResult">NZ$0M</span>
                    </div>
                    <div class="result-item">
                        <span class="result-label">Post-Money Valuation:</span>
                        <span class="result-value" id="postMoneyResult">NZ$0M</span>
                    </div>
                    <div class="result-item">
                        <span class="result-label">Total New Investment:</span>
                        <span class="result-value" id="totalNewInvestment">NZ$0M</span>
                    </div>
                    <div class="result-item">
                        <span class="result-label">Implied Valuation Multiple:</span>
                        <span class="result-value" id="valuationMultiple">0x</span>
                    </div>
                </div>
                
                <div class="result-card">
                    <h3>PCG Investment Requirements</h3>
                    <div class="result-item">
                        <span class="result-label">PCG Existing Value:</span>
                        <span class="result-value" id="pcgExistingValue">NZ$0M</span>
                    </div>
                    <div class="result-item">
                        <span class="result-label">PCG New Investment:</span>
                        <span class="result-value" id="pcgNewInvestment">NZ$0M</span>
                    </div>
                    <div class="result-item">
                        <span class="result-label">PCG Total Value:</span>
                        <span class="result-value" id="pcgTotalValue">NZ$0M</span>
                    </div>
                    <div class="result-item">
                        <span class="result-label">PCG Diluted %:</span>
                        <span class="result-value" id="pcgDiluted">0%</span>
                    </div>
                </div>
                
                <div class="result-card">
                    <h3>Share Distribution</h3>
                    <div class="shareholding-grid">
                        <div class="share-item">
                            <div class="share-holder">PCG Class A</div>
                            <div class="share-amount" id="pcgShares">0</div>
                        </div>
                        <div class="share-item">
                            <div class="share-holder">Partnership Class A</div>
                            <div class="share-amount" id="partnershipShares">0</div>
                        </div>
                        <div class="share-item">
                            <div class="share-holder">Others Class A</div>
                            <div class="share-amount" id="othersShares">0</div>
                        </div>
                        <div class="share-item">
                            <div class="share-holder">Total Class B</div>
                            <div class="share-amount" id="totalClassB">0</div>
                        </div>
                    </div>
                </div>
                
                <div class="result-card">
                    <h3>Other Investors</h3>
                    <div class="result-item">
                        <span class="result-label">Remaining Shareholding:</span>
                        <span class="result-value" id="othersPercentage">0%</span>
                    </div>
                    <div class="result-item">
                        <span class="result-label">Capital Required:</span>
                        <span class="result-value" id="othersInvestment">NZ$0M</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <script>
        // Track which fields are locked
        const lockedFields = new Set();
        let currentMode = 'valuation';
        
        function formatNumber(num) {
            return new Intl.NumberFormat('en-NZ').format(Math.round(num));
        }
        
        function toggleLock(fieldId) {
            const input = document.getElementById(fieldId);
            const lockIcon = input.parentElement.querySelector('.lock-toggle');
            
            if (lockedFields.has(fieldId)) {
                lockedFields.delete(fieldId);
                input.classList.remove('locked');
                lockIcon.textContent = '🔓';
            } else {
                lockedFields.add(fieldId);
                input.classList.add('locked');
                lockIcon.textContent = '🔒';
            }
            
            calculateScenario();
        }
        
        function setMode(mode) {
            currentMode = mode;
            
            // Update button states
            document.querySelectorAll('.mode-btn').forEach(btn => {
                btn.classList.remove('active');
                if (btn.textContent.toLowerCase().includes(mode.toLowerCase()) || 
                    (mode === 'valuation' && btn.textContent.includes('Fix Valuations')) ||
                    (mode === 'investment' && btn.textContent.includes('Fix Investment')) ||
                    (mode === 'ownership' && btn.textContent.includes('Fix Ownership')) ||
                    (mode === 'flexible' && btn.textContent.includes('Flexible'))) {
                    btn.classList.add('active');
                }
            });
            
            // Clear all locks
            lockedFields.clear();
            document.querySelectorAll('.lock-toggle').forEach(icon => {
                icon.textContent = '🔓';
            });
            document.querySelectorAll('input').forEach(input => {
                input.classList.remove('locked');
            });
            
            // Set default locks based on mode
            switch(mode) {
                case 'valuation':
                    toggleLock('preValuation');
                    toggleLock('postValuation');
                    break;
                case 'investment':
                    toggleLock('partnershipInvestment');
                    break;
                case 'ownership':
                    toggleLock('pcgTarget');
                    toggleLock('partnershipTarget');
                    break;
            }
            
            calculateScenario();
        }
        
        function calculateScenario() {
            // Get all input values
            let preValuation = parseFloat(document.getElementById('preValuation').value) || 0;
            let postValuation = parseFloat(document.getElementById('postValuation').value) || 0;
            const pcgExisting = parseFloat(document.getElementById('pcgExisting').value) || 0;
            let pcgTarget = parseFloat(document.getElementById('pcgTarget').value) || 0;
            let partnershipInvestment = parseFloat(document.getElementById('partnershipInvestment').value) || 0;
            let partnershipTarget = parseFloat(document.getElementById('partnershipTarget').value) || 0;
            const classAShares = parseInt(document.getElementById('classAShares').value) || 0;
            const classBShares = parseInt(document.getElementById('classBShares').value) || 0;
            
            // Clear warnings
            const warningEl = document.getElementById('warning');
            warningEl.classList.remove('show');
            warningEl.textContent = '';
            
            // Clear calculated states
            document.querySelectorAll('input').forEach(input => {
                if (!lockedFields.has(input.id)) {
                    input.classList.remove('calculated');
                }
            });
            
            // Calculate based on locked fields
            if (lockedFields.has('postValuation') && lockedFields.has('partnershipTarget') && partnershipTarget > 0) {
                // Calculate partnership investment from post-money and target %
                partnershipInvestment = postValuation * (partnershipTarget / 100);
                document.getElementById('partnershipInvestment').value = partnershipInvestment.toFixed(2);
                document.getElementById('partnershipInvestment').classList.add('calculated');
            } else if (lockedFields.has('partnershipInvestment') && lockedFields.has('partnershipTarget') && partnershipTarget > 0) {
                // Calculate post-money from investment and target %
                postValuation = partnershipInvestment / (partnershipTarget / 100);
                document.getElementById('postValuation').value = postValuation.toFixed(2);
                document.getElementById('postValuation').classList.add('calculated');
            } else if (lockedFields.has('partnershipInvestment') && lockedFields.has('postValuation') && postValuation > 0) {
                // Calculate partnership target % from investment and post-money
                partnershipTarget = (partnershipInvestment / postValuation) * 100;
                document.getElementById('partnershipTarget').value = partnershipTarget.toFixed(2);
                document.getElementById('partnershipTarget').classList.add('calculated');
            }
            
            // Ensure we have required values
            if (!preValuation || !postValuation) {
                return;
            }
            
            // Calculate dilution
            const dilutionFactor = preValuation / postValuation;
            const pcgDilutedPercentage = pcgExisting * dilutionFactor;
            
            // Calculate PCG new investment
            let pcgNewInvestment = 0;
            if (lockedFields.has('pcgTarget')) {
                // Fixed target: calculate investment needed
                const pcgNewPercentageNeeded = pcgTarget - pcgDilutedPercentage;
                pcgNewInvestment = pcgNewPercentageNeeded > 0 ? (pcgNewPercentageNeeded / 100) * postValuation : 0;
            } else {
                // Calculate PCG's natural percentage after dilution
                pcgTarget = pcgDilutedPercentage;
                document.getElementById('pcgTarget').value = pcgTarget.toFixed(2);
                document.getElementById('pcgTarget').classList.add('calculated');
            }
            
            // Calculate total new investment
            const totalNewInvestment = postValuation - preValuation;
            
            // Calculate other investors
            const othersPercentage = 100 - pcgTarget - partnershipTarget;
            const othersExistingPercentage = 100 - pcgExisting;
            const othersExistingValue = preValuation * (othersExistingPercentage / 100);
            const othersPostValue = postValuation * (othersPercentage / 100);
            const othersNewInvestment = Math.max(0, othersPostValue - othersExistingValue);
            
            // Validate
            if (pcgTarget + partnershipTarget > 100) {
                warningEl.textContent = '⚠️ Warning: PCG and Partnership target shareholdings exceed 100%';
                warningEl.classList.add('show');
            }
            
            if (Math.abs((partnershipInvestment + pcgNewInvestment + othersNewInvestment) - totalNewInvestment) > 0.1) {
                if (warningEl.textContent) warningEl.textContent += '\n';
                warningEl.textContent += '⚠️ Note: Individual investments may not sum exactly due to rounding';
                warningEl.classList.add('show');
            }
            
            // Calculate values
            const pcgExistingValue = preValuation * (pcgExisting / 100);
            const pcgTotalValue = (pcgTarget / 100) * postValuation;
            
            // Calculate share distribution
            const pcgShares = Math.round(classAShares * (pcgTarget / 100));
            const partnershipShares = Math.round(classAShares * (partnershipTarget / 100));
            const othersShares = classAShares - pcgShares - partnershipShares;
            
            // Update results
            document.getElementById('preMoneyResult').textContent = `NZ$${preValuation.toFixed(1)}M`;
            document.getElementById('postMoneyResult').textContent = `NZ$${postValuation.toFixed(1)}M`;
            document.getElementById('totalNewInvestment').textContent = `NZ$${totalNewInvestment.toFixed(1)}M`;
            document.getElementById('valuationMultiple').textContent = `${(postValuation / preValuation).toFixed(2)}x`;
            
            document.getElementById('pcgExistingValue').textContent = `NZ$${pcgExistingValue.toFixed(1)}M`;
            document.getElementById('pcgNewInvestment').textContent = `NZ$${pcgNewInvestment.toFixed(1)}M`;
            document.getElementById('pcgTotalValue').textContent = `NZ$${pcgTotalValue.toFixed(1)}M`;
            document.getElementById('pcgDiluted').textContent = `${pcgDilutedPercentage.toFixed(1)}%`;
            
            document.getElementById('pcgShares').textContent = formatNumber(pcgShares);
            document.getElementById('partnershipShares').textContent = formatNumber(partnershipShares);
            document.getElementById('othersShares').textContent = formatNumber(othersShares);
            document.getElementById('totalClassB').textContent = formatNumber(classBShares);
            
            document.getElementById('othersPercentage').textContent = `${othersPercentage.toFixed(1)}%`;
            document.getElementById('othersInvestment').textContent = `NZ$${othersNewInvestment.toFixed(1)}M`;
        }
        
        // Initialize with valuation mode
        window.addEventListener('DOMContentLoaded', function() {
            setMode('valuation');
        });
    </script>
</body>
</html>
