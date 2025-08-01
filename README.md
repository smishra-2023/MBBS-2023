<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pharmacology Drug Index</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-image: linear-gradient(to top, #f3e7e9 0%, #e3eeff 99%, #e3eeff 100%);
            color: #1f2937;
        }
        .highlight {
            background-color: #a7f3d0;
            color: #047857;
            font-weight: 600;
            border-radius: 3px;
        }
        
        /* Accordion Styling */
        details > summary {
            list-style: none;
            cursor: pointer;
            padding: 1rem 1.5rem;
            background-color: #ffffff;
            border: 1px solid #e5e7eb;
            border-radius: 0.75rem;
            font-weight: 700;
            font-size: 1.1rem;
            color: #111827;
            transition: all 0.2s ease-in-out;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
        }
        details > summary:hover {
            background-color: #f9fafb;
            border-color: #d1d5db;
        }
        details > summary::-webkit-details-marker {
            display: none;
        }
        .summary-icon {
            transition: transform 0.2s ease-in-out;
            color: #10b981;
        }
        details[open] > summary .summary-icon {
            transform: rotate(90deg);
        }
        details[open] > summary {
            background-color: #f0fdfa;
            border-bottom-left-radius: 0;
            border-bottom-right-radius: 0;
            border-color: #a7f3d0;
        }
        .content-box {
            padding: 1.5rem;
            border: 1px solid #e5e7eb;
            border-top: none;
            border-bottom-left-radius: 0.75rem;
            border-bottom-right-radius: 0.75rem;
            background-color: #ffffff;
        }

        /* Drug Class and List Styling */
        .drug-class {
            font-weight: 700;
            font-size: 1.1rem;
            color: #047857;
            margin-top: 1.5rem;
            margin-bottom: 0.75rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid #d1fae5;
        }
        .drug-class:first-child {
            margin-top: 0;
        }
        .drug-list {
            list-style-type: none;
            padding-left: 0;
            margin-top: 0.5rem;
            color: #374151;
        }
        .drug-list li {
            padding: 0.75rem 0;
            display: flex;
            align-items: flex-start;
            border-bottom: 1px solid #f3f4f6;
        }
        .drug-list li:last-child {
            border-bottom: none;
        }
        .drug-list li::before {
            content: '•';
            color: #10b981;
            font-weight: bold;
            margin-right: 0.75em;
            line-height: 1.6;
            flex-shrink: 0;
        }
        .drug-item-container {
            flex-grow: 1;
        }
        .drug-display-line {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            font-size: 1rem;
            font-weight: 500;
        }

        /* --- Box Styling --- */
        .info-box {
            margin-top: 0.75rem;
            padding: 0.75rem 1rem;
            border-left-width: 4px;
            border-radius: 0.375rem;
        }
        .info-title {
            font-weight: 600;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }
        .info-list {
            list-style-type: disc;
            padding-left: 1.25rem;
            font-size: 0.9rem;
            margin-top: 0.25rem;
        }

        /* Compact Tag Styling */
        .reason-tag {
            font-size: 0.75rem;
            font-weight: 600;
            padding: 0.125rem 0.5rem;
            border-radius: 9999px;
            margin-left: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            flex-shrink: 0;
            line-height: 1.5;
        }
        .reason-text {
            font-style: italic;
            color: #4b5563;
            margin-left: 0.5rem;
            font-size: 0.875rem;
            flex-shrink: 0;
        }

        .doc-tag { background-color: #d1fae5; color: #065f46; }
        .antidote-tag { background-color: #fefce8; color: #854d0e; }

        .indications-box { background-color: #eff6ff; border-color: #3b82f6; }
        .indications-title { color: #1e40af; }
        .indications-list { color: #1d4ed8; }

        .side-effects-box { background-color: #fff1f2; border-color: #f43f5e; }
        .side-effects-title { color: #be123c; }
        .side-effects-list { color: #dc2626; }
    </style>
</head>
<body class="p-4 sm:p-6 md:p-8">

    <div class="max-w-5xl mx-auto">
        <header class="text-center mb-10">
            <h1 class="text-4xl sm:text-5xl font-extrabold text-slate-800 tracking-tight">Pharmacology Drug Index</h1>
            <p class="mt-3 text-lg text-slate-600">Based on Dr. GRG notes AND KD Tripathi</p>
            <p class="mt-1 text-md text-slate-500">By Suyash Mishra, MBBS 2023</p>
        </header>

        <div class="mb-8 p-4 bg-white rounded-xl shadow-sm sticky top-4 z-10 border border-gray-200">
            <div class="flex flex-col sm:flex-row gap-4">
                <input type="text" id="searchInput" placeholder="Search for a drug, class, or use..." class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 transition-shadow">
                <button id="clearBtn" class="px-6 py-3 bg-slate-600 text-white font-semibold rounded-lg hover:bg-slate-700 transition-colors shadow-sm">Clear</button>
            </div>
            <p id="noResults" class="text-center text-slate-500 mt-4 hidden">No matching drugs found.</p>
        </div>

        <div class="space-y-4" id="drugIndex">
             <p id="loading" class="text-center text-slate-500 mt-4 animate-pulse">Loading drug index...</p>
        </div>
        
        <footer class="text-center mt-12 text-sm text-gray-500">
            <p>&copy; 2024 Suyash Mishra, MBBS 2023. All rights reserved.</p>
        </footer>
    </div>

    <script>
    document.addEventListener('DOMContentLoaded', () => {

        const drugData = [
            {
                "system": "Autonomic Nervous System",
                "categories": [
                    {
                        "name": "Cholinergic Drugs",
                        "subcategories": [
                            {"class": "Directly Acting (Muscarinic Agonists)", "drugs": [{"name": "Pilocarpine", "otherIndications": ["Glaucoma (topical miotic)", "Angle Closure Glaucoma"]}, {"name": "Bethanechol", "otherIndications": ["Atonic bladder"]}, {"name": "Methacholine", "otherIndications": ["Tachycardia", "Arrhythmias"]}, {"name": "Carbachol"}]},
                            {"class": "Indirectly Acting (AChE Inhibitors)", "drugs": [{"name": "Physostigmine", "doc": "for Atropine Poisoning"}, {"name": "Neostigmine", "otherIndications": ["Myasthenia Gravis", "Cobra Bite", "Reversal of muscle relaxants", "Post-op paralytic ileus", "Post-op urine retention"]}, {"name": "Pyridostigmine", "doc": "for Myasthenia Gravis"}, {"name": "Donepezil", "doc": "for Alzheimer's Disease"}, {"name": "Rivastigmine"}, {"name": "Galantamine"}, {"name": "Tacrine", "sideEffects": ["Hepatotoxic"]}]}
                        ]
                    },
                    {
                        "name": "Anti-Cholinergic Drugs",
                        "subcategories": [
                            {"class": "Antimuscarinics", "classSideEffects": ["Dry mouth, Delirium", "Hyperthermia", "Agitation", "Tachycardia", "Urinary Retention", "Blurred vision (Accommodation lost)", "Photophobia"], "drugs": [{"name": "Atropine", "doc": "for OP/Carbamate Poisoning, Bradycardia, AV block & Early Mushroom Poisoning", "otherIndications": ["Pre-anesthetic Medication"]}, {"name": "Homatropine", "otherIndications": ["Fundoscopy", "Refraction testing", "Iridocyclitis"]}, {"name": "Cyclopentolate", "otherIndications": ["Fundoscopy", "Refraction testing", "Iridocyclitis"]}, {"name": "Tropicamide", "otherIndications": ["Fundoscopy", "Refraction testing", "Iridocyclitis"]}, {"name": "Ipratropium", "otherIndications": ["Bronchial asthma", "COPD"], "sideEffects": ["Paradoxical bronchoconstriction"]}, {"name": "Tiotropium", "otherIndications": ["Bronchial asthma", "COPD"]}, {"name": "Glycopyrrolate", "otherIndications": ["Pre-anesthetic Medication"]}, {"name": "Dicyclomine"}, {"name": "Hyoscine (Scopolamine)", "doc": "for Motion Sickness"}, {"name": "Benztropine"}, {"name": "Trihexyphenidyl (Benzhexol)", "doc": "for Drug-Induced Parkinsonism"}, {"name": "Procyclidine"}, {"name": "Biperiden"}, {"name": "Oxybutynin", "otherIndications": ["Overactive bladder"]}, {"name": "Tolterodine", "otherIndications": ["Overactive bladder"]}, {"name": "Darifenacin", "otherIndications": ["Overactive bladder"]}, {"name": "Solifenacin", "otherIndications": ["Overactive bladder"]}, {"name": "Trospium", "otherIndications": ["Overactive bladder"]}, {"name": "Flavoxate", "otherIndications": ["Overactive bladder"]}, {"name": "Pirenzepine", "otherIndications": ["Peptic ulcer"]}, {"name": "Telenzepine", "otherIndications": ["Peptic ulcer"]}]}
                        ]
                    },
                    {
                        "name": "Adrenergic Drugs",
                        "subcategories": [
                            {"class": "Alpha-1 Agonists", "classSideEffects": ["Can cause rhinitis medicamentosa (nasal drops)"], "drugs": [{"name": "Phenylephrine", "otherIndications": ["Mydriasis without cycloplegia", "Nasal decongestant", "Shock"]}, {"name": "Methoxamine", "otherIndications": ["Shock"]}, {"name": "Midodrine", "otherIndications": ["Shock"]}, {"name": "Oxymetazoline", "otherIndications": ["Nasal decongestant"]}, {"name": "Xylometazoline", "otherIndications": ["Nasal decongestant"]}, {"name": "Mephentermine", "otherIndications": ["Shock"]}]},
                            {"class": "Alpha-2 Agonists", "drugs": [{"name": "Clonidine", "otherIndications": ["Hypertension"]}, {"name": "Methyldopa", "doc": "for Hypertension in Pregnancy"}, {"name": "Brimonidine", "sideEffects": ["Brain suppression in Infants (Apnea)"]}, {"name": "Apraclonidine", "sideEffects": ["Lid retraction"]}]},
                            {"class": "Beta-1 Agonists", "drugs": [{"name": "Dobutamine", "doc": "for Cardiogenic Shock", "otherIndications": ["CHF"]}]},
                            {"class": "Beta-2 Agonists", "drugs": [{"name": "Salbutamol (Albuterol)", "doc": "for Acute Asthma"}, {"name": "Terbutaline", "otherIndications": ["Asthma", "Tocolytic"]}, {"name": "Salmeterol", "otherIndications": ["Asthma"]}, {"name": "Formoterol", "otherIndications": ["Asthma"]}, {"name": "Ritodrine", "otherIndications": ["Tocolytic (preterm labour)"]}, {"name": "Isoxsuprine", "otherIndications": ["Tocolytic (preterm labour)"]}]},
                            {"class": "Beta-3 Agonists", "drugs": [{"name": "Mirabegron", "otherIndications": ["Overactive bladder"]}, {"name": "Vibegron", "otherIndications": ["Overactive bladder"]}]},
                            {"class": "Mixed Alpha & Beta Agonists", "drugs": [{"name": "Adrenaline (Epinephrine)", "doc": "for Anaphylactic Shock", "otherIndications": ["Cardiac Arrest", "With Local Anesthetics"]}, {"name": "Noradrenaline (Norepinephrine)", "doc": "for Septic Shock", "otherIndications": ["CHF"]}, {"name": "Dopamine", "doc": "for Cardiogenic & Septic Shock with Oliguria", "otherIndications": ["CHF"]}, {"name": "Isoprenaline (Isoproterenol)", "otherIndications": ["CHF", "Asthma"]}, {"name": "Ephedrine", "otherIndications": ["Nasal decongestant"]}, {"name": "Pseudoephedrine", "otherIndications": ["Nasal decongestant"]}]}
                        ]
                    },
                    {
                        "name": "Anti-Adrenergic Drugs",
                        "subcategories": [
                            {"class": "Alpha Blockers", "classSideEffects": ["First Dose (Postural) Hypotension", "Severe tachycardia (non-selective)"], "drugs": [{"name": "Phenoxybenzamine", "otherIndications": ["Pheochromocytoma"]}, {"name": "Phentolamine", "otherIndications": ["Cheese Reaction", "Clonidine withdrawal"]}, {"name": "Prazosin", "doc": "for Scorpion Sting", "otherIndications": ["BPH", "Hypertension", "Raynaud's disease"]}, {"name": "Terazosin", "otherIndications": ["BPH", "Hypertension", "Raynaud's disease"]}, {"name": "Doxazosin", "otherIndications": ["BPH", "Hypertension", "Raynaud's disease"]}, {"name": "Alfuzosin", "otherIndications": ["BPH"]}, {"name": "Tamsulosin", "doc": "for BPH in normotensive patients"}, {"name": "Silodosin", "otherIndications": ["BPH"]}]},
                            {"class": "Beta Blockers (Non-selective)", "classSideEffects": ["Bradycardia", "AV Block", "Acute CHF", "Asthma", "Peripheral Vascular Disease", "Diabetes Mellitus issues", "Variant Angina"], "drugs": [{"name": "Propranolol", "doc": "for Migraine Prophylaxis & Thyrotoxicosis", "otherIndications": ["Hypertension", "Angina", "MI", "CHF", "Arrhythmia", "Performance anxiety", "Akathisia", "Essential tremors", "Glaucoma"]}, {"name": "Timolol"}, {"name": "Sotalol"}, {"name": "Nadolol"}, {"name": "Pindolol"}, {"name": "Labetalol"}, {"name": "Carvedilol"}, {"name": "Alprenolol"}]},
                            {"class": "Beta Blockers (Cardioselective - Beta-1)", "classSideEffects": ["Bradycardia", "AV Block", "Acute CHF"], "drugs": [{"name": "Atenolol"}, {"name": "Metoprolol"}, {"name": "Esmolol"}, {"name": "Acebutolol"}, {"name": "Bisoprolol"}, {"name": "Betaxolol"}, {"name": "Nebivolol"}, {"name": "Celiprolol"}]},
                            {"class": "Sympathetic Neuron Blockers", "drugs": [{"name": "Reserpine"}, {"name": "Guanethidine"}, {"name": "Metyrosine"}]}
                        ]
                    },
                    {
                        "name": "Glaucoma Drugs",
                        "subcategories": [
                            {"class": "Prostaglandin Analogs", "drugs": [{"name": "Latanoprost", "doc": "for Primary Open Angle Glaucoma", "sideEffects": ["Pigmentation of Iris (Heterochromia Iridis)", "Growth of eyelashes (Hypertrichosis)", "Fluid in macula (Macular edema)"]}, {"name": "Bimatoprost"}]},
                            {"class": "Beta Blockers", "drugs": [{"name": "Timolol"}, {"name": "Betaxolol"}]},
                            {"class": "Alpha-2 Agonists", "drugs": [{"name": "Brimonidine", "sideEffects": ["Brain suppression in Infants (Apnea)"]}, {"name": "Apraclonidine", "sideEffects": ["Lid retraction"]}]},
                            {"class": "Carbonic Anhydrase Inhibitors", "drugs": [{"name": "Dorzolamide"}, {"name": "Brinzolamide"}, {"name": "Acetazolamide", "doc": "for Acute Congestive Glaucoma & Mountain Sickness"}]},
                            {"class": "Miotics", "classSideEffects": ["Cataract", "Stenosis of NLD"], "drugs": [{"name": "Pilocarpine"}, {"name": "Physostigmine"}]},
                            {"class": "Rho Kinase Inhibitors", "drugs": [{"name": "Netarsudil", "sideEffects": ["Conjunctival hyperemia", "Cornea verticillata"]}]}
                        ]
                    }
                ]
            },
            {
                "system": "Autacoids",
                "categories": [
                    {
                        "name": "Histamine & Serotonin",
                        "subcategories": [
                            {"class": "H1 Antihistamines (1st Gen)", "classSideEffects": ["Sedation", "Anti-cholinergic effects (dry mouth, urinary retention etc.)"], "drugs": [{"name": "Diphenhydramine"}, {"name": "Dimenhydrinate"}, {"name": "Chlorpheniramine"}, {"name": "Promethazine"}, {"name": "Cyproheptadine"}, {"name": "Hydroxyzine"}, {"name": "Cyclizine"}, {"name": "Meclizine"}, {"name": "Pheniramine"}, {"name": "Cinnarizine"}]},
                            {"class": "H1 Antihistamines (2nd Gen)", "classSideEffects": ["QT prolongation (Terfenadine, Astemizole)"], "drugs": [{"name": "Loratadine"}, {"name": "Desloratadine"}, {"name": "Cetirizine"}, {"name": "Levocetirizine"}, {"name": "Fexofenadine"}, {"name": "Azelastine"}, {"name": "Olopatadine"}, {"name": "Astemizole"}, {"name": "Terfenadine"}]},
                            {"class": "H3 Inverse Agonist", "drugs": [{"name": "Pitolisant"}, {"name": "Tiprolisant"}]},
                            {"class": "5-HT1A Agonist", "drugs": [{"name": "Buspirone", "otherIndications": ["Anxiety"]}]},
                            {"class": "5-HT1B/1D Agonists (Triptans)", "classSideEffects": ["Coronary artery spasm"], "drugs": [{"name": "Sumatriptan", "doc": "for Acute Migraine"}, {"name": "Rizatriptan"}, {"name": "Naratriptan"}, {"name": "Zolmitriptan"}, {"name": "Eletriptan"}, {"name": "Frovatriptan"}]},
                            {"class": "5-HT2 Antagonists", "drugs": [{"name": "Clozapine"}, {"name": "Olanzapine"}, {"name": "Cyproheptadine"}]},
                            {"class": "5-HT3 Antagonists", "drugs": [{"name": "Ondansetron", "doc": "for Chemotherapy/Radiotherapy/Post-operative Vomiting"}, {"name": "Granisetron"}, {"name": "Dolasetron"}, {"name": "Palonosetron"}, {"name": "Tropisetron"}]},
                            {"class": "5-HT4 Agonists", "drugs": [{"name": "Cisapride", "otherIndications": ["GERD"]}, {"name": "Mosapride", "otherIndications": ["GERD"]}, {"name": "Prucalopride", "otherIndications": ["GERD"]}, {"name": "Tegaserod"}]}
                        ]
                    },
                    {
                        "name": "Migraine Drugs",
                        "subcategories": [
                            {"class": "Acute Attack", "drugs": [{"name": "Aspirin"}, {"name": "Ibuprofen"}, {"name": "Naproxen"}, {"name": "Diclofenac"}, {"name": "Sumatriptan"}, {"name": "Rizatriptan"}, {"name": "Ergotamine", "sideEffects": ["Increased vomiting", "Gangrene"]}, {"name": "Lasmiditan"}, {"name": "Rimegepant"}, {"name": "Ubrogepant"}, {"name": "Olcegepant"}]},
                            {"class": "Prophylaxis", "drugs": [{"name": "Propranolol", "doc": "for Migraine Prophylaxis"}, {"name": "Amitriptyline"}, {"name": "Valproate"}, {"name": "Topiramate"}, {"name": "Flunarizine"}, {"name": "Erenumab"}, {"name": "Fremanezumab"}, {"name": "Galcanezumab"}, {"name": "Eptinezumab"}]}
                        ]
                    },
                    {
                        "name": "PGs and NSAIDs",
                        "subcategories": [
                            {"class": "Prostaglandin Analogs", "drugs": [{"name": "Misoprostol", "otherIndications": ["NSAID-induced Peptic Ulcer", "Abortion", "Cervical ripening"]}, {"name": "Alprostadil", "otherIndications": ["Erectile dysfunction", "To keep Ductus Arteriosus patent"]}, {"name": "Latanoprost", "doc": "for Primary Open Angle Glaucoma", "sideEffects": ["Pigmentation of Iris (Heterochromia iridis)", "Growth of eyelashes (Hypertrichosis)", "Fluid in macula (Macular edema)"]}, {"name": "Carboprost", "otherIndications": ["Postpartum Hemorrhage (PPH)"]}, {"name": "Iloprost", "otherIndications": ["Pulmonary Hypertension"]}, {"name": "Epoprostenol"}]},
                            {"class": "Non-selective COX Inhibitors (NSAIDs)", "classSideEffects": ["Peptic Ulcer Disease"], "drugs": [{"name": "Aspirin", "sideEffects": ["Reye's syndrome (in children with viral infection)", "Hyperuricemia", "Salicylism (Respiratory Alkalosis -> Metabolic Acidosis)"]}, {"name": "Ibuprofen"}, {"name": "Naproxen"}, {"name": "Diclofenac"}, {"name": "Indomethacin", "doc": "for Patent Ductus Arteriosus", "sideEffects": ["Sedation and headache"]}, {"name": "Ketorolac"}, {"name": "Piroxicam"}, {"name": "Meloxicam"}, {"name": "Mefenamic Acid"}, {"name": "Sulindac"}, {"name": "Nimesulide", "sideEffects": ["Hepatotoxicity (withdrawn for use in children)"]}, {"name": "Paracetamol (Acetaminophen)", "sideEffects": ["Hepatotoxicity in overdose"]}]},
                            {"class": "Selective COX-2 Inhibitors", "classSideEffects": ["Increased risk of MI and stroke"], "drugs": [{"name": "Celecoxib"}, {"name": "Etoricoxib"}, {"name": "Parecoxib"}, {"name": "Rofecoxib"}, {"name": "Valdecoxib"}, {"name": "Lumiracoxib", "sideEffects": ["Liver toxicity (withdrawn)"]}]}
                        ]
                    },
                    {
                        "name": "Gout and Rheumatoid Arthritis",
                        "subcategories": [
                            {"class": "Acute Gout", "drugs": [{"name": "Colchicine", "doc": "for Familial Mediterranean Fever", "otherIndications": ["Acute Gout", "Cirrhosis", "Sarcoidosis"]}, {"name": "NSAIDs (Indomethacin, Naproxen)", "doc": "for Acute Gout"}]},
                            {"class": "Chronic Gout (Urate Lowering)", "drugs": [{"name": "Allopurinol", "doc": "for Chronic Gout"}, {"name": "Febuxostat"}, {"name": "Probenecid"}, {"name": "Sulfinpyrazone"}, {"name": "Lesinurad"}, {"name": "Rasburicase"}, {"name": "Pegloticase"}]},
                            {"class": "Conventional DMARDs", "drugs": [{"name": "Methotrexate", "doc": "for Rheumatoid Arthritis"}, {"name": "Sulfasalazine", "otherIndications": ["Ulcerative Colitis", "Ankylosing Spondylitis"]}, {"name": "Leflunomide"}, {"name": "Hydroxychloroquine"}, {"name": "Azathioprine"}, {"name": "Penicillamine", "otherIndications": ["Wilson's disease (Copper poisoning)"]}, {"name": "Tofacitinib", "sideEffects": ["Increased risk of infections"]}, {"name": "Baricitinib", "sideEffects": ["Increased risk of infections"]}]},
                            {"class": "Biological DMARDs", "classSideEffects": ["Increased risk of infections (Contraindicated in TB and Hepatitis B)"], "drugs": [{"name": "Etanercept", "otherIndications": ["Crohn's disease", "Psoriasis"]}, {"name": "Infliximab", "otherIndications": ["Crohn's disease", "Psoriasis"]}, {"name": "Adalimumab", "otherIndications": ["Crohn's disease", "Psoriasis"]}, {"name": "Golimumab", "otherIndications": ["Crohn's disease", "Psoriasis"]}, {"name": "Certolizumab", "otherIndications": ["Crohn's disease", "Psoriasis"]}, {"name": "Anakinra"}, {"name": "Tocilizumab"}, {"name": "Sarilumab"}, {"name": "Abatacept"}, {"name": "Rituximab"}]}
                        ]
                    }
                ]
            },
            {
                "system": "Cardiovascular System",
                "categories": [
                    {
                        "name": "Congestive Heart Failure",
                        "subcategories": [
                            {"class": "Diuretics", "classSideEffects": ["Hypokalemia", "Hyponatremia", "Hyperglycemia", "Hyperlipidemia", "Hyperuricemia"], "drugs": [{"name": "Furosemide"}, {"name": "Bumetanide"}, {"name": "Torsemide"}, {"name": "Hydrochlorothiazide"}, {"name": "Spironolactone", "sideEffects": ["Gynecomastia"]}, {"name": "Eplerenone"}]},
                            {"class": "RAAS Inhibitors", "classSideEffects": ["Dry cough and Angioedema (ACE inhibitors)", "Postural hypotension", "Hyperkalemia"], "drugs": [{"name": "Enalapril"}, {"name": "Lisinopril"}, {"name": "Ramipril"}, {"name": "Valsartan"}, {"name": "Losartan"}, {"name": "Sacubitril"}]},
                            {"class": "Beta Blockers", "drugs": [{"name": "Carvedilol"}, {"name": "Metoprolol"}, {"name": "Bisoprolol"}]},
                            {"class": "Inotropes", "drugs": [{"name": "Digoxin", "otherIndications": ["Atrial Fibrillation"], "sideEffects": ["Nausea, Vomiting (most common)", "Arrhythmias (Ventricular bigeminy; Most specific is NPAT with AV Block)", "Xanthopsia (Yellow Vision)", "Gynecomastia"]}, {"name": "Dobutamine"}, {"name": "Dopamine"}, {"name": "Milrinone"}, {"name": "Inamrinone (Amrinone)"}]},
                            {"class": "Vasodilators", "drugs": [{"name": "Hydralazine"}, {"name": "Isosorbide Dinitrate"}, {"name": "Sodium Nitroprusside"}]},
                            {"class": "Newer Agents", "drugs": [{"name": "Ivabradine", "sideEffects": ["Visual Acuity changes"]}, {"name": "Vericiguat"}, {"name": "Tolvaptan"}, {"name": "Conivaptan"}]}
                        ]
                    },
                    {
                        "name": "Ischemic Heart Disease (Angina)",
                        "subcategories": [
                            {"class": "Nitrates", "classSideEffects": ["Tolerance"], "drugs": [{"name": "Nitroglycerin (Glyceryl Trinitrate)", "doc": "for Acute Attack of Angina", "otherIndications": ["Biliary colic", "Cyanide poisoning", "MI", "Esophageal spasm", "CHF"]}, {"name": "Isosorbide Dinitrate"}, {"name": "Isosorbide Mononitrate"}, {"name": "Pentaerythrityl Tetranitrate (PETN)"}, {"name": "Amyl Nitrite"}]},
                            {"class": "Beta Blockers", "drugs": [{"name": "Propranolol"}, {"name": "Atenolol"}, {"name": "Metoprolol"}]},
                            {"class": "Calcium Channel Blockers", "classSideEffects": ["Headache", "Constipation", "Gum hypertrophy"], "drugs": [{"name": "Verapamil"}, {"name": "Diltiazem"}, {"name": "Amlodipine"}, {"name": "Nifedipine"}]},
                            {"class": "Potassium Channel Openers", "drugs": [{"name": "Nicorandil"}]},
                            {"class": "Other Antianginal Drugs", "drugs": [{"name": "Ranolazine"}, {"name": "Trimetazidine"}, {"name": "Ivabradine", "sideEffects": ["Visual acuity changes"]}, {"name": "Fasudil"}]}
                        ]
                    },
                    {
                        "name": "Antihypertensives",
                        "subcategories": [
                            {"class": "Diuretics", "drugs": [{"name": "Hydrochlorothiazide"}, {"name": "Chlorthalidone"}, {"name": "Indapamide"}, {"name": "Furosemide"}, {"name": "Spironolactone", "doc": "for Resistant HTN, Conn's Syndrome & Edema in Cirrhosis"}]},
                            {"class": "ACE Inhibitors", "classSideEffects": ["Cough", "Angioedema", "Taste alteration (Dysgeusia)", "Postural hypotension", "Hyperkalemia"], "drugs": [{"name": "Captopril"}, {"name": "Enalapril"}, {"name": "Lisinopril"}, {"name": "Ramipril"}, {"name": "Perindopril"}, {"name": "Fosinopril"}, {"name": "Moexipril"}, {"name": "Trandolapril"}]},
                            {"class": "Angiotensin II Receptor Blockers (ARBs)", "drugs": [{"name": "Losartan"}, {"name": "Valsartan"}, {"name": "Irbesartan"}, {"name": "Candesartan"}, {"name": "Telmisartan"}, {"name": "Olmesartan"}, {"name": "Eprosartan"}]},
                            {"class": "Direct Renin Inhibitors", "drugs": [{"name": "Aliskiren"}, {"name": "Remikiren"}, {"name": "Enalkiren"}]},
                            {"class": "Calcium Channel Blockers", "drugs": [{"name": "Amlodipine"}, {"name": "Nifedipine"}, {"name": "Felodipine"}, {"name": "Nicardipine", "otherIndications": ["Hypertensive Emergency"]}, {"name": "Verapamil"}, {"name": "Diltiazem"}, {"name": "Clinidipine"}]},
                            {"class": "Beta Blockers", "drugs": [{"name": "Atenolol"}, {"name": "Metoprolol"}, {"name": "Propranolol"}, {"name": "Nebivolol"}]},
                            {"class": "Alpha Blockers", "drugs": [{"name": "Prazosin"}, {"name": "Doxazosin"}]},
                            {"class": "Centrally Acting", "drugs": [{"name": "Clonidine", "sideEffects": ["Rebound Hypertension on sudden stoppage"]}, {"name": "Methyldopa", "sideEffects": ["Hemolytic anaemia"]}]},
                            {"class": "Vasodilators", "drugs": [{"name": "Hydralazine", "sideEffects": ["SLE-like syndrome"]}, {"name": "Minoxidil", "otherIndications": ["Alopecia"], "sideEffects": ["Hirsutism"]}, {"name": "Sodium Nitroprusside"}, {"name": "Diazoxide", "otherIndications": ["Insulinoma"], "sideEffects": ["Decreases insulin release"]}]}
                        ]
                    },
                    {
                        "name": "Anti-Arrhythmic Drugs",
                        "subcategories": [
                            {"class": "Class I (Sodium Channel Blockers)", "drugs": [{"name": "Quinidine"}, {"name": "Procainamide"}, {"name": "Lidocaine (Lignocaine)", "doc": "for Digoxin-induced & Post-MI Ventricular Arrhythmias"}, {"name": "Phenytoin"}, {"name": "Flecainide", "otherIndications": ["WPW syndrome"]}, {"name": "Propafenone"}, {"name": "Tocainide"}]},
                            {"class": "Class II (Beta Blockers)", "drugs": [{"name": "Propranolol"}, {"name": "Metoprolol"}, {"name": "Esmolol"}, {"name": "Sotalol"}]},
                            {"class": "Class III (Potassium Channel Blockers)", "drugs": [{"name": "Amiodarone", "otherIndications": ["Used in all arrhythmias except Torsades de Pointes"], "sideEffects": ["Thyroid dysfunction (hypo/hyper)", "Peripheral neuropathy", "Myocardial depression", "Lung fibrosis", "Liver toxicity", "Corneal deposits", "Photosensitivity (blue man syndrome)"]}, {"name": "Dronedarone"}, {"name": "Sotalol"}, {"name": "Ibutilide", "otherIndications": ["Atrial fibrillation"]}, {"name": "Dofetilide", "otherIndications": ["Atrial fibrillation"]}, {"name": "Bretylium", "otherIndications": ["Ventricular fibrillation"]}]},
                            {"class": "Class IV (Calcium Channel Blockers)", "drugs": [{"name": "Verapamil"}, {"name": "Diltiazem"}]},
                            {"class": "Miscellaneous", "drugs": [{"name": "Adenosine", "doc": "for Paroxysmal Supraventricular Tachycardia (PSVT)"}, {"name": "Digoxin"}, {"name": "Magnesium Sulfate", "doc": "for Torsades De Pointes"}, {"name": "Atropine", "doc": "for Bradycardia & AV Block"}]}
                        ]
                    },
                    {
                        "name": "Anti-Dyslipidemic Drugs",
                        "subcategories": [
                            {"class": "Statins (HMG-CoA Reductase Inhibitors)", "classSideEffects": ["Myopathy", "Hepatotoxicity", "Hyperglycemia (New onset DM)"], "drugs": [{"name": "Atorvastatin"}, {"name": "Rosuvastatin"}, {"name": "Simvastatin"}, {"name": "Pravastatin"}, {"name": "Lovastatin"}, {"name": "Fluvastatin"}, {"name": "Pitavastatin"}]},
                            {"class": "Fibrates", "classSideEffects": ["Gall stones", "Myopathy (Gemfibrozil)"], "drugs": [{"name": "Fenofibrate"}, {"name": "Gemfibrozil"}, {"name": "Clofibrate"}]},
                            {"class": "Bile Acid Sequestrants", "drugs": [{"name": "Cholestyramine"}, {"name": "Colestipol"}]},
                            {"class": "Cholesterol Absorption Inhibitors", "drugs": [{"name": "Ezetimibe"}]},
                            {"class": "Nicotinic Acid", "classSideEffects": ["Flushing and itching", "Hyperuricemia", "Hepatotoxicity", "Insulin resistance"], "drugs": [{"name": "Niacin"}]},
                            {"class": "PCSK9 Inhibitors", "drugs": [{"name": "Alirocumab"}, {"name": "Evinacumab"}, {"name": "Inclisiran"}]},
                            {"class": "Other", "drugs": [{"name": "Lomitapide"}, {"name": "Mipomersen"}, {"name": "Anacetrapib"}]}
                        ]
                    }
                ]
            },
            {
                "system": "Kidney",
                "categories": [
                    {
                        "name": "Diuretics",
                        "subcategories": [
                            {"class": "Loop Diuretics", "classSideEffects": ["Hypokalemia", "Hypomagnesemia", "Hyponatremia", "Hyperglycemia", "Hyperlipidemia", "Hyperuricemia", "Loses Calcium"], "drugs": [{"name": "Furosemide"}, {"name": "Bumetanide"}, {"name": "Torsemide"}]},
                            {"class": "Thiazide & Thiazide-like Diuretics", "classSideEffects": ["Hypokalemia", "Hypomagnesemia", "Hyponatremia", "Hyperglycemia", "Hyperlipidemia", "Hyperuricemia", "Increases Calcium"], "drugs": [{"name": "Hydrochlorothiazide"}, {"name": "Chlorthalidone"}, {"name": "Indapamide"}, {"name": "Metolazone"}]},
                            {"class": "Potassium-Sparing Diuretics", "classSideEffects": ["Hyperkalemia", "Metabolic Acidosis"], "drugs": [{"name": "Spironolactone", "sideEffects": ["Gynecomastia"]}, {"name": "Eplerenone"}, {"name": "Amiloride"}, {"name": "Triamterene"}]},
                            {"class": "Carbonic Anhydrase Inhibitors", "classSideEffects": ["Metabolic Acidosis", "Hypokalemia", "Paraesthesia", "Renal Stones"], "drugs": [{"name": "Acetazolamide", "doc": "for Acute Congestive Glaucoma & Mountain Sickness", "otherIndications": ["Alkalinization of urine", "Epilepsy"]}]},
                            {"class": "Osmotic Diuretics", "drugs": [{"name": "Mannitol"}]}
                        ]
                    }
                ]
            },
            {
                "system": "Endocrine System",
                "categories": [
                    {
                        "name": "Pancreas (Diabetes)",
                        "subcategories": [
                            {"class": "Insulins", "classSideEffects": ["Hypoglycemia (most dangerous)", "Lipodystrophy"], "drugs": [{"name": "Insulin (Regular, NPH, Lente)"}, {"name": "Lispro"}, {"name": "Aspart"}, {"name": "Glulisine"}, {"name": "Glargine"}, {"name": "Afrezza (Inhaled)"}, {"name": "Exubera"}]},
                            {"class": "Sulfonylureas", "classSideEffects": ["Hypoglycemia", "Weight gain", "Cholestatic Jaundice", "Disulfiram like reaction", "ADH release", "Dilutional hyponatremia"], "drugs": [{"name": "Glibenclamide (Glyburide)"}, {"name": "Glipizide"}, {"name": "Glimepiride"}, {"name": "Gliclazide"}, {"name": "Tolbutamide"}, {"name": "Chlorpropamide"}]},
                            {"class": "Biguanides", "classSideEffects": ["Megaloblastic Anemia (with Metformin)", "Lactic acidosis (more with Phenformin)"], "drugs": [{"name": "Metformin", "doc": "for Type 2 DM", "otherIndications": ["PCOD"]}, {"name": "Phenformin"}]},
                            {"class": "Thiazolidinediones (Glitazones)", "classSideEffects": ["Hepatotoxicity", "Na+ and water Retention", "Predispose to osteoporotic fractures", "Risk of urinary Bladder carcinoma (Pioglitazone)"], "drugs": [{"name": "Pioglitazone"}, {"name": "Rosiglitazone"}]},
                            {"class": "Alpha-Glucosidase Inhibitors", "classSideEffects": ["Flatulence (most common)"], "drugs": [{"name": "Acarbose"}, {"name": "Miglitol"}, {"name": "Voglibose"}]},
                            {"class": "DPP-4 Inhibitors (Gliptins)", "classSideEffects": ["Nasopharyngitis (most common)", "Pancreatitis"], "drugs": [{"name": "Sitagliptin"}, {"name": "Vildagliptin"}, {"name": "Saxagliptin"}, {"name": "Linagliptin"}, {"name": "Alogliptin"}]},
                            {"class": "GLP-1 Receptor Agonists (Incretin Mimetics)", "classSideEffects": ["Acute pancreatitis (major)", "Nausea (most common)", "Increased risk of Medullary Carcinoma of Thyroid"], "drugs": [{"name": "Exenatide"}, {"name": "Liraglutide"}, {"name": "Dulaglutide"}, {"name": "Semaglutide"}, {"name": "Albiglutide"}]},
                            {"class": "SGLT2 Inhibitors (Gliflozins)", "classSideEffects": ["Urinary Tract Infections (urosepsis)", "Genital Tract Infections (e.g. Fournier's gangrene)"], "drugs": [{"name": "Canagliflozin"}, {"name": "Dapagliflozin"}, {"name": "Empagliflozin"}, {"name": "Ertugliflozin"}]},
                            {"class": "Meglitinides", "drugs": [{"name": "Repaglinide"}, {"name": "Nateglinide"}]},
                            {"class": "Amylin Analogs", "drugs": [{"name": "Pramlintide", "sideEffects": ["Hypoglycemia"]}]},
                            {"class": "Dual GIP/GLP-1 Agonist", "drugs": [{"name": "Tirzepatide"}]}
                        ]
                    },
                    {
                        "name": "Thyroid",
                        "subcategories": [
                            {"class": "Thyroid Hormones", "drugs": [{"name": "Levothyroxine (T4)", "doc": "for Hypothyroidism & Myxedema Coma"}, {"name": "Liothyronine (T3)"}]},
                            {"class": "Anti-thyroid Drugs (Thioamides)", "classSideEffects": ["Can cause congenital malformation (choanal atresia and aplasia cutis)"], "drugs": [{"name": "Propylthiouracil (PTU)"}, {"name": "Methimazole"}, {"name": "Carbimazole"}]}
                        ]
                    },
                    {
                        "name": "Adrenal Hormones",
                        "subcategories": [
                            {"class": "Glucocorticoids", "drugs": [{"name": "Hydrocortisone"}, {"name": "Prednisone"}, {"name": "Prednisolone"}, {"name": "Methylprednisolone"}, {"name": "Dexamethasone"}, {"name": "Beclomethasone"}, {"name": "Budesonide"}, {"name": "Triamcinolone"}, {"name": "Fludrocortisone"}]},
                            {"class": "Mineralocorticoid Antagonists", "drugs": [{"name": "Spironolactone"}, {"name": "Eplerenone"}]},
                            {"class": "Synthesis Inhibitors", "drugs": [{"name": "Ketoconazole"}]}
                        ]
                    },
                    {
                        "name": "Bone Metabolism (Osteoporosis)",
                        "subcategories": [
                            {"class": "Bisphosphonates", "classSideEffects": ["Esophageal toxicity/esophageal ulcers", "Osteonecrosis of mandible"], "drugs": [{"name": "Alendronate"}, {"name": "Risedronate"}, {"name": "Zoledronic Acid", "sideEffects": ["Renal Failure"]}]},
                            {"class": "SERMs", "classSideEffects": ["Thromboembolism"], "drugs": [{"name": "Raloxifene"}]},
                            {"class": "PTH Analogs", "classSideEffects": ["Increase the risk of osteosarcoma"], "drugs": [{"name": "Teriparatide"}]},
                            {"class": "RANKL Inhibitor", "drugs": [{"name": "Denosumab"}]},
                            {"class": "Other", "drugs": [{"name": "Calcitonin"}, {"name": "Strontium Ranelate", "sideEffects": ["Thromboembolism"]}]}
                        ]
                    },
                    {
                        "name": "Hypothalamic & Pituitary",
                        "subcategories": [
                            {"class": "GnRH Agonists", "drugs": [{"name": "Leuprolide"}, {"name": "Goserelin"}, {"name": "Nafarelin"}, {"name": "Buserelin"}, {"name": "Histrelin"}]},
                            {"class": "GnRH Antagonists", "drugs": [{"name": "Ganirelix"}, {"name": "Cetrorelix"}, {"name": "Degarelix"}, {"name": "Abarelix"}, {"name": "Elagolix"}]},
                            {"class": "Somatostatin Analogs", "drugs": [{"name": "Octreotide", "otherIndications": ["Acromegaly", "Islet cell tumors", "Secretory diarrhea", "Esophageal varices"]}]},
                            {"class": "Growth Hormone / Antagonist", "drugs": [{"name": "Somatropin"}, {"name": "Pegvisomant", "sideEffects": ["Visual problems"]}]},
                            {"class": "Dopamine Agonists", "otherIndications": ["Acromegaly", "Suppression of lactation", "Hyperprolactinemia", "Parkinsonism"], "drugs": [{"name": "Bromocriptine"}, {"name": "Cabergoline"}]},
                            {"class": "Vasopressin (ADH) / Analogs", "drugs": [{"name": "Vasopressin"}, {"name": "Desmopressin", "doc": "for Central Diabetes Insipidus", "otherIndications": ["Von Willebrand disease", "Hemophilia"]}, {"name": "Terlipressin"}]},
                            {"class": "Oxytocin / Antagonist", "drugs": [{"name": "Oxytocin", "doc": "for Postpartum Hemorrhage & Augmentation of Labor", "otherIndications": ["Ejection of milk", "Breast engorgement"]}, {"name": "Atosiban"}]},
                            {"class": "Other", "drugs": [{"name": "Corticotropin (ACTH)"}, {"name": "Follitropin"}, {"name": "Teduglutide"}]}
                        ]
                    },
                    {
                        "name": "Sex Hormones & Modulators",
                        "subcategories": [
                            {"class": "Estrogens", "classSideEffects": ["Increased risk of cancer (endometrium, breast)", "Increased risk of thromboembolism"], "drugs": [{"name": "Estradiol"}, {"name": "Estriol"}, {"name": "Estrone"}, {"name": "Ethinylestradiol"}, {"name": "Diethylstilbestrol"}]},
                            {"class": "Progestins", "drugs": [{"name": "Progesterone"}, {"name": "Medroxyprogesterone"}, {"name": "Norethisterone"}, {"name": "Levonorgestrel"}, {"name": "Norgestrel"}, {"name": "Norgestimate"}, {"name": "Desogestrel"}, {"name": "Drospirenone"}]},
                            {"class": "SERMs", "drugs": [{"name": "Tamoxifen"}, {"name": "Raloxifene"}, {"name": "Clomiphene", "sideEffects": ["Multiple pregnancy"]}]},
                            {"class": "Aromatase Inhibitors", "drugs": [{"name": "Letrozole"}]},
                            {"class": "Androgens / Anabolic Steroids", "classSideEffects": ["Hepatotoxicity", "Impotence"], "drugs": [{"name": "Testosterone"}]},
                            {"class": "Antiandrogens", "drugs": [{"name": "Flutamide"}, {"name": "Bicalutamide"}, {"name": "Nilutamide"}, {"name": "Finasteride"}, {"name": "Dutasteride"}]},
                            {"class": "Antiprogestins / SPRMs", "drugs": [{"name": "Mifepristone"}, {"name": "Ulipristal"}, {"name": "Onapristone"}]}
                        ]
                    }
                ]
            },
            {
                "system": "Central Nervous System",
                "categories": [
                    {
                        "name": "Sedative-Hypnotics",
                        "subcategories": [
                            {"class": "Benzodiazepines", "classSideEffects": ["Hangover (long-acting)", "Anterograde amnesia"], "drugs": [{"name": "Diazepam"}, {"name": "Lorazepam"}, {"name": "Alprazolam"}, {"name": "Clonazepam"}, {"name": "Midazolam"}, {"name": "Temazepam"}, {"name": "Oxazepam"}, {"name": "Chlordiazepoxide"}, {"name": "Nitrazepam"}, {"name": "Flurazepam"}, {"name": "Estazolam"}, {"name": "Triazolam"}, {"name": "Clobazam"}]},
                            {"class": "Barbiturates", "classSideEffects": ["Steep DRC (Relatively unsafe)", "Enzyme Inducers", "Addiction", "Anterograde amnesia"], "drugs": [{"name": "Phenobarbital", "sideEffects": ["Hyperkinesia in children"]}, {"name": "Pentobarbital"}, {"name": "Thiopentone"}, {"name": "Secobarbital"}]},
                            {"class": "Z-Drugs (Non-BZD Hypnotics)", "drugs": [{"name": "Zolpidem"}, {"name": "Zopiclone"}, {"name": "Zaleplon"}]},
                            {"class": "Melatonin Agonist", "classSideEffects": ["Psychiatric adverse effects (overdose)"], "drugs": [{"name": "Melatonin"}]},
                            {"class": "Other", "drugs": [{"name": "Buspirone"}, {"name": "Flumazenil (Antidote)"}]}
                        ]
                    },
                    {
                        "name": "Anti-Epileptic Drugs",
                        "subcategories": [
                            {"class": "Broad Spectrum", "drugs": [{"name": "Valproate (Sodium Valproate)", "otherIndications": ["Bipolar Disorder", "Prophylaxis of migraine"], "sideEffects": ["Vomiting", "Alopecia/Curling of hair", "Liver disease (hepatotoxicity)", "Pancreatitis", "Rash-allergy", "Obesity", "Ataxia (in overdose)", "Teratogenicity (most teratogenic AED)"]}, {"name": "Lamotrigine", "sideEffects": ["Steven Johnson Syndrome", "Toxic Epidermal Necrolysis"]}, {"name": "Levetiracetam", "sideEffects": ["CNS side effects (aggression, irritability, mood changes)"]}, {"name": "Topiramate", "otherIndications": ["Migraine prophylaxis"]}, {"name": "Zonisamide"}, {"name": "Felbamate", "sideEffects": ["Bone Marrow Suppression", "Hepatotoxic"]}]},
                            {"class": "Narrow Spectrum (Focal Seizures)", "drugs": [{"name": "Carbamazepine", "doc": "for Trigeminal Neuralgia & Focal Seizures", "otherIndications": ["Diabetes Insipidus", "Bipolar Disorder"]}, {"name": "Oxcarbazepine"}, {"name": "Phenytoin", "sideEffects": ["Hirsutism", "Hypertrophy of gums", "Osteomalacia", "Fetal Hydantoin syndrome (teratogenic)", "Megaloblastic Anemia", "Arrhythmia (in overdose)", "Lymph node enlargement", "Insulin (favored in DM)", "Vitamin K deficiency issues", "Vertigo (cerebellar symptoms)"]}, {"name": "Gabapentin", "doc": "for Neuropathic pain (Diabetic neuropathy, Post Herpetic neuralgia)"}, {"name": "Pregabalin"}, {"name": "Tiagabine"}]},
                            {"class": "Narrow Spectrum (Absence Seizures)", "drugs": [{"name": "Ethosuximide"}]},
                            {"class": "Other", "drugs": [{"name": "Phenobarbital"}, {"name": "Clonazepam"}, {"name": "Vigabatrin"}, {"name": "Brivaracetam"}, {"name": "Perampanel"}]}
                        ]
                    },
                    {
                        "name": "Antipsychotics",
                        "subcategories": [
                            {"class": "Typical (1st Generation)", "classSideEffects": ["Extra Pyramidal Symptoms (EPS)", "Hyperprolactinemia", "Dryness, blurring of vision, urinary retention", "Hypotension", "Sedation", "Seizures"], "drugs": [{"name": "Haloperidol"}, {"name": "Chlorpromazine"}, {"name": "Fluphenazine"}, {"name": "Thioridazine"}, {"name": "Trifluoperazine"}, {"name": "Droperidol"}, {"name": "Thiothixene"}]},
                            {"class": "Atypical (2nd Generation)", "classSideEffects": ["Metabolic syndrome (Increased Glucose, Lipids, Weight gain, Insulin Resistance)"], "drugs": [{"name": "Clozapine", "doc": "for resistant Schizophrenia", "sideEffects": ["Agranulocytosis", "Seizures", "Myocarditis", "Sedation", "Sialorrhea", "Contra-indicated in glaucoma"]}, {"name": "Olanzapine"}, {"name": "Risperidone", "sideEffects": ["Maximum risk of extrapyramidal symptoms among atypicals", "Hyperprolactinemia"]}, {"name": "Quetiapine", "sideEffects": ["Causes Cataracts"]}, {"name": "Ziprasidone", "sideEffects": ["Causes Torsades de Pointes (QT interval prolongation)"]}, {"name": "Aripiprazole"}]}
                        ]
                    },
                    {
                        "name": "Antidepressants & Mood Stabilizers",
                        "subcategories": [
                            {"class": "SSRIs", "drugs": [{"name": "Fluoxetine"}, {"name": "Sertraline"}, {"name": "Paroxetine"}, {"name": "Citalopram"}, {"name": "Escitalopram"}, {"name": "Fluvoxamine"}]},
                            {"class": "SNRIs", "drugs": [{"name": "Venlafaxine"}, {"name": "Duloxetine"}]},
                            {"class": "TCAs", "classSideEffects": ["Anti-cholinergic effects", "Postural hypotension", "H1-Blockade (sedation)", "Seizures", "Arrhythmias", "Metabolic acidosis"], "drugs": [{"name": "Amitriptyline"}, {"name": "Imipramine"}, {"name": "Nortriptyline"}, {"name": "Desipramine"}, {"name": "Doxepin"}]},
                            {"class": "MAOIs", "drugs": [{"name": "Phenelzine"}, {"name": "Tranylcypromine"}, {"name": "Selegiline"}, {"name": "Rasagiline"}]},
                            {"class": "Atypical Antidepressants", "drugs": [{"name": "Bupropion"}, {"name": "Mirtazapine"}, {"name": "Trazodone"}, {"name": "Amineptine"}]},
                            {"class": "Mood Stabilizers", "classSideEffects": ["Diarrhea", "Ataxia", "Tinnitus (Warning features of toxicity)"], "drugs": [{"name": "Lithium", "doc": "for Prophylaxis of Bipolar Disorder", "otherIndications": ["Acute Mania", "Depression", "Neutropenia"]}, {"name": "Valproate"}, {"name": "Carbamazepine"}, {"name": "Lamotrigine"}]}
                        ]
                    },
                    {
                        "name": "Neurodegenerative Diseases",
                        "subcategories": [
                            {"class": "Parkinson's Disease", "drugs": [{"name": "Levodopa", "sideEffects": ["Hypotension", "Arrhythmias", "Hypertension", "Vomiting", "Dyskinesia", "Abnormal behavior", "Psychosis"]}, {"name": "Carbidopa"}, {"name": "Pramipexole"}, {"name": "Ropinirole"}, {"name": "Bromocriptine"}, {"name": "Selegiline"}, {"name": "Rasagiline"}, {"name": "Entacapone"}, {"name": "Tolcapone", "sideEffects": ["Toxic to liver"]}, {"name": "Amantadine", "otherIndications": ["Antiviral for Influenza A virus"], "sideEffects": ["Ankle edema (reversible)", "Livedo reticularis"]}, {"name": "Benztropine"}, {"name": "Safinamide"}]},
                            {"class": "Alzheimer's Disease", "drugs": [{"name": "Donepezil", "doc": "for Alzheimer's Disease"}, {"name": "Rivastigmine"}, {"name": "Galantamine"}, {"name": "Memantine"}, {"name": "Adalimumab"}]}
                        ]
                    },
                    {
                        "name": "Opioids & Drugs of Abuse",
                        "subcategories": [
                            {"class": "Opioid Agonists", "drugs": [{"name": "Morphine"}, {"name": "Codeine"}, {"name": "Fentanyl"}, {"name": "Sufentanil"}, {"name": "Remifentanil"}, {"name": "Methadone"}, {"name": "Tramadol"}, {"name": "Pentazocine"}]},
                            {"class": "Opioid Antagonists / Partial Agonists", "drugs": [{"name": "Naloxone"}, {"name": "Naltrexone"}, {"name": "Buprenorphine"}, {"name": "Nalbuphine"}]},
                            {"class": "Stimulants", "drugs": [{"name": "Amphetamine"}, {"name": "Methylphenidate", "doc": "for ADHD"}, {"name": "Cocaine", "sideEffects": ["Vasoconstriction and hypertension", "Tactile hallucinations (cocaine bugs)", "Palatine perforation", "Agitation"]}, {"name": "Modafinil", "doc": "for Narcolepsy"}]}
                        ]
                    }
                ]
            },
            {
                "system": "Anesthetics & Muscle Relaxants",
                "categories": [
                    {
                        "name": "General Anesthetics",
                        "subcategories": [
                            {"class": "Inhaled", "drugs": [{"name": "Halothane"}, {"name": "Isoflurane"}, {"name": "Sevoflurane"}, {"name": "Desflurane"}, {"name": "Nitrous Oxide"}]},
                            {"class": "Intravenous", "drugs": [{"name": "Propofol"}, {"name": "Ketamine"}, {"name": "Etomidate"}, {"name": "Thiopentone"}, {"name": "Midazolam"}]}
                        ]
                    },
                    {
                        "name": "Local Anesthetics",
                        "subcategories": [
                            {"class": "Amides", "drugs": [{"name": "Lidocaine (Lignocaine)"}, {"name": "Bupivacaine"}, {"name": "Ropivacaine"}]},
                            {"class": "Esters", "drugs": [{"name": "Cocaine"}]}
                        ]
                    },
                    {
                        "name": "Skeletal Muscle Relaxants",
                        "subcategories": [
                            {"class": "Depolarizing", "drugs": [{"name": "Succinylcholine"}]},
                            {"class": "Non-Depolarizing", "drugs": [{"name": "Pancuronium"}, {"name": "Vecuronium"}, {"name": "Rocuronium"}, {"name": "Atracurium"}, {"name": "Cisatracurium"}]},
                            {"class": "Centrally Acting", "drugs": [{"name": "Baclofen"}, {"name": "Tizanidine"}]}
                        ]
                    }
                ]
            },
            {
                "system": "Antimicrobial Agents",
                "categories": [
                    {
                        "name": "Antibacterial (Cell Wall Synthesis Inhibitors)",
                        "subcategories": [
                            {"class": "Penicillins", "drugs": [{"name": "Penicillin G"}, {"name": "Penicillin V"}, {"name": "Amoxicillin"}, {"name": "Ampicillin"}, {"name": "Cloxacillin"}, {"name": "Nafcillin"}, {"name": "Piperacillin"}, {"name": "Ticarcillin"}]},
                            {"class": "Cephalosporins", "drugs": [{"name": "Cephalexin"}, {"name": "Cefazolin"}, {"name": "Cefuroxime"}, {"name": "Cefaclor"}, {"name": "Cefprozil"}, {"name": "Cefotaxime"}, {"name": "Ceftriaxone"}, {"name": "Ceftazidime"}, {"name": "Cefixime"}, {"name": "Cefdinir"}, {"name": "Cefpodoxime"}, {"name": "Cefepime"}, {"name": "Cefoperazone"}]},
                            {"class": "Carbapenems", "drugs": [{"name": "Imipenem"}, {"name": "Meropenem"}, {"name": "Ertapenem"}]},
                            {"class": "Monobactams", "drugs": [{"name": "Aztreonam"}]},
                            {"class": "Beta-Lactamase Inhibitors", "drugs": [{"name": "Clavulanic Acid (in Amoxicillin)"}, {"name": "Sulbactam"}, {"name": "Tazobactam"}]},
                            {"class": "Glycopeptides", "drugs": [{"name": "Vancomycin"}, {"name": "Teicoplanin"}, {"name": "Telavancin"}]}
                        ]
                    },
                    {
                        "name": "Antibacterial (Other Mechanisms)",
                        "subcategories": [
                            {"class": "Protein Synthesis Inhibitors (30S)", "drugs": [{"name": "Gentamicin"}, {"name": "Amikacin"}, {"name": "Tobramycin"}, {"name": "Streptomycin"}, {"name": "Kanamycin"}, {"name": "Netilmicin"}, {"name": "Tetracycline", "sideEffects": ["Teeth and bone problems"]}, {"name": "Doxycycline"}, {"name": "Minocycline"}, {"name": "Tigecycline"}, {"name": "Demeclocycline"}]},
                            {"class": "Protein Synthesis Inhibitors (50S)", "drugs": [{"name": "Erythromycin"}, {"name": "Azithromycin"}, {"name": "Clarithromycin"}, {"name": "Clindamycin"}, {"name": "Linezolid"}, {"name": "Chloramphenicol"}, {"name": "Quinupristin-dalfopristin"}]},
                            {"class": "Fluoroquinolones", "classSideEffects": ["Cartilage and tendon damage"], "drugs": [{"name": "Ciprofloxacin"}, {"name": "Ofloxacin"}, {"name": "Levofloxacin"}, {"name": "Moxifloxacin"}, {"name": "Norfloxacin"}, {"name": "Trovafloxacin"}, {"name": "Sparfloxacin"}, {"name": "Nalidixic Acid"}]},
                            {"class": "Folate Antagonists", "drugs": [{"name": "Sulfamethoxazole"}, {"name": "Sulfadiazine"}, {"name": "Sulfasalazine"}, {"name": "Trimethoprim"}, {"name": "Cotrimoxazole"}]},
                            {"class": "Other", "drugs": [{"name": "Metronidazole"}, {"name": "Nitrofurantoin"}, {"name": "Rifaximin"}, {"name": "Daptomycin"}, {"name": "Colistin"}, {"name": "Polymyxin B"}, {"name": "Fosfomycin"}, {"name": "Spectinomycin"}]}
                        ]
                    },
                    {
                        "name": "Antimycobacterial (TB & Leprosy)",
                        "subcategories": [
                            {"class": "Tuberculosis", "drugs": [{"name": "Isoniazid (INH)"}, {"name": "Rifampicin (Rifampin)"}, {"name": "Pyrazinamide"}, {"name": "Ethambutol"}, {"name": "Streptomycin"}, {"name": "Rifabutin"}, {"name": "Rifapentine"}, {"name": "Cycloserine"}]},
                            {"class": "Leprosy", "drugs": [{"name": "Dapsone"}, {"name": "Rifampicin"}, {"name": "Clofazimine"}]}
                        ]
                    },
                    {
                        "name": "Antifungal Drugs",
                        "subcategories": [
                            {"class": "Polyenes", "drugs": [{"name": "Amphotericin B"}, {"name": "Nystatin"}]},
                            {"class": "Azoles", "drugs": [{"name": "Ketoconazole"}, {"name": "Fluconazole"}, {"name": "Itraconazole"}, {"name": "Voriconazole"}, {"name": "Posaconazole"}, {"name": "Miconazole"}, {"name": "Clotrimazole"}]},
                            {"class": "Echinocandins", "drugs": [{"name": "Caspofungin"}]},
                            {"class": "Other", "drugs": [{"name": "Terbinafine"}, {"name": "Griseofulvin"}, {"name": "Flucytosine"}]}
                        ]
                    },
                    {
                        "name": "Antiviral Drugs",
                        "subcategories": [
                            {"class": "Antiherpes", "drugs": [{"name": "Acyclovir"}, {"name": "Valacyclovir"}, {"name": "Ganciclovir"}, {"name": "Valganciclovir"}, {"name": "Foscarnet"}, {"name": "Cidofovir"}]},
                            {"class": "Anti-influenza", "drugs": [{"name": "Oseltamivir"}, {"name": "Zanamivir"}, {"name": "Amantadine"}, {"name": "Rimantadine"}]},
                            {"class": "Anti-HIV (NRTIs)", "drugs": [{"name": "Zidovudine (AZT)"}, {"name": "Lamivudine"}, {"name": "Abacavir"}, {"name": "Tenofovir"}, {"name": "Didanosine"}, {"name": "Stavudine"}, {"name": "Zalcitabine"}]},
                            {"class": "Anti-HIV (NNRTIs)", "drugs": [{"name": "Efavirenz"}, {"name": "Nevirapine"}]},
                            {"class": "Anti-HIV (Protease Inhibitors)", "drugs": [{"name": "Ritonavir"}, {"name": "Lopinavir"}, {"name": "Atazanavir"}, {"name": "Darunavir"}, {"name": "Saquinavir"}, {"name": "Indinavir"}, {"name": "Nelfinavir"}, {"name": "Tipranavir"}]},
                            {"class": "Anti-HIV (Other)", "drugs": [{"name": "Raltegravir"}, {"name": "Dolutegravir"}, {"name": "Enfuvirtide"}, {"name": "Maraviroc"}]},
                            {"class": "Anti-Hepatitis", "drugs": [{"name": "Interferon-alfa"}, {"name": "Ribavirin"}, {"name": "Lamivudine"}, {"name": "Adefovir"}, {"name": "Entecavir"}, {"name": "Telbivudine"}, {"name": "Sofosbuvir"}, {"name": "Boceprevir"}, {"name": "Dasabuvir"}]}
                        ]
                    },
                    {
                        "name": "Antiparasitic Drugs",
                        "subcategories": [
                            {"class": "Antimalarials", "drugs": [{"name": "Chloroquine"}, {"name": "Hydroxychloroquine"}, {"name": "Quinine"}, {"name": "Mefloquine"}, {"name": "Primaquine"}, {"name": "Artemether-Lumefantrine"}, {"name": "Proguanil"}, {"name": "Pyrimethamine"}, {"name": "Sulfadoxine"}, {"name": "Atovaquone"}, {"name": "Halofantrine"}, {"name": "Tafenoquine"}]},
                            {"class": "Anthelmintics", "drugs": [{"name": "Albendazole"}, {"name": "Mebendazole"}, {"name": "Pyrantel Pamoate"}, {"name": "Praziquantel"}, {"name": "Ivermectin"}, {"name": "Diethylcarbamazine (DEC)"}, {"name": "Thiabendazole"}, {"name": "Piperazine"}, {"name": "Niclosamide"}]},
                            {"class": "Antiprotozoal", "drugs": [{"name": "Metronidazole"}, {"name": "Tinidazole"}, {"name": "Secnidazole"}, {"name": "Paromomycin"}, {"name": "Sodium Stibogluconate (SSG)"}, {"name": "Pentamidine"}]}
                        ]
                    }
                ]
            },
            {
                "system": "Anticancer & Immunosuppressants",
                "categories": [
                    {
                        "name": "Cytotoxic Drugs",
                        "subcategories": [
                            {"class": "Alkylating Agents", "drugs": [{"name": "Cyclophosphamide"}, {"name": "Ifosfamide"}, {"name": "Chlorambucil"}, {"name": "Melphalan"}, {"name": "Busulfan"}, {"name": "Lomustine"}, {"name": "Dacarbazine"}, {"name": "Temozolomide"}, {"name": "Thiotepa"}, {"name": "Procarbazine"}]},
                            {"class": "Platinum Compounds", "drugs": [{"name": "Cisplatin"}, {"name": "Carboplatin"}]},
                            {"class": "Antimetabolites", "drugs": [{"name": "Methotrexate"}, {"name": "Pemetrexed"}, {"name": "Fluorouracil (5-FU)"}, {"name": "Cytarabine"}, {"name": "Gemcitabine"}, {"name": "Mercaptopurine (6-MP)"}, {"name": "Trimetrexate"}, {"name": "Raltitrexed"}]},
                            {"class": "Antitumor Antibiotics", "drugs": [{"name": "Doxorubicin"}, {"name": "Daunorubicin"}, {"name": "Idarubicin"}, {"name": "Mitoxantrone"}, {"name": "Dactinomycin"}, {"name": "Mitomycin C"}]},
                            {"class": "Microtubule Inhibitors", "drugs": [{"name": "Vincristine"}, {"name": "Vinblastine"}, {"name": "Vinorelbine"}, {"name": "Paclitaxel"}]},
                            {"class": "Topoisomerase Inhibitors", "drugs": [{"name": "Etoposide"}, {"name": "Irinotecan"}, {"name": "Topotecan"}]}
                        ]
                    },
                    {
                        "name": "Targeted Therapy & Monoclonal Antibodies",
                        "subcategories": [
                            {"class": "Tyrosine Kinase Inhibitors", "drugs": [{"name": "Imatinib"}, {"name": "Gefitinib"}, {"name": "Erlotinib"}, {"name": "Crizotinib"}, {"name": "Afatinib"}]},
                            {"class": "Monoclonal Antibodies", "drugs": [{"name": "Rituximab"}, {"name": "Trastuzumab"}, {"name": "Adalimumab"}, {"name": "Infliximab"}, {"name": "Omalizumab"}, {"name": "Abciximab"}]},
                            {"class": "Other Targeted Agents", "drugs": [{"name": "Vorinostat"}]}
                        ]
                    },
                    {
                        "name": "Immunosuppressants",
                        "subcategories": [
                            {"class": "Calcineurin Inhibitors", "drugs": [{"name": "Cyclosporine"}, {"name": "Tacrolimus"}]},
                            {"class": "mTOR Inhibitors", "drugs": [{"name": "Sirolimus"}]},
                            {"class": "Antiproliferative", "drugs": [{"name": "Azathioprine"}, {"name": "Mycophenolate Mofetil"}]},
                            {"class": "Monoclonal Antibodies / Biologics", "drugs": [{"name": "Basiliximab"}, {"name": "Infliximab"}, {"name": "Adalimumab"}, {"name": "Rituximab"}, {"name": "Abatacept"}]}
                        ]
                    }
                ]
            },
            {
                "system": "Miscellaneous Drugs",
                "categories": [
                    {
                        "name": "Miscellaneous Drugs",
                        "subcategories": [
                            {"class": "Hematology", "drugs": [{"name": "Heparin"}, {"name": "Enoxaparin"}, {"name": "Fondaparinux"}, {"name": "Warfarin", "sideEffects": ["Nasal hypoplasia (teratogenic)", "Calcific stippling of epiphyses (teratogenic)", "Eye defects (teratogenic)", "Hearing loss (teratogenic)"]}, {"name": "Dabigatran"}, {"name": "Rivaroxaban"}, {"name": "Aspirin"}, {"name": "Clopidogrel"}, {"name": "Prasugrel"}, {"name": "Ticlopidine"}, {"name": "Abciximab"}, {"name": "Eptifibatide"}, {"name": "Tirofiban"}, {"name": "Alteplase"}, {"name": "Reteplase"}, {"name": "Tenecteplase"}, {"name": "Streptokinase"}, {"name": "Urokinase"}, {"name": "Aminocaproic acid"}, {"name": "Tranexamic Acid"}, {"name": "Filgrastim"}, {"name": "Pegfilgrastim"}, {"name": "Oprelvekin"}, {"name": "Ferrous Sulfate"}, {"name": "Folinic Acid (Leucovorin)"}, {"name": "Vitamin K"}, {"name": "Protamine Sulfate", "antidoteFor": "Heparin Overdose"}]},
                            {"class": "Respiratory", "drugs": [{"name": "Salbutamol"}, {"name": "Salmeterol"}, {"name": "Ipratropium"}, {"name": "Tiotropium"}, {"name": "Theophylline"}, {"name": "Montelukast"}, {"name": "Zafirlukast"}, {"name": "Zileuton"}, {"name": "Cromolyn (Nedocromil)"}, {"name": "Codeine"}, {"name": "Dextromethorphan"}, {"name": "Guaifenesin"}, {"name": "Acetylcysteine"}]},
                            {"class": "Gastrointestinal", "drugs": [{"name": "Omeprazole"}, {"name": "Lansoprazole"}, {"name": "Pantoprazole"}, {"name": "Esomeprazole"}, {"name": "Rabeprazole"}, {"name": "Ranitidine"}, {"name": "Cimetidine"}, {"name": "Famotidine"}, {"name": "Nizatidine"}, {"name": "Sucralfate"}, {"name": "Misoprostol"}, {"name": "Loperamide"}, {"name": "Diphenoxylate"}, {"name": "Bisacodyl"}, {"name": "Senna"}, {"name": "Lactulose"}, {"name": "Docusates"}, {"name": "Metoclopramide"}, {"name": "Domperidone"}, {"name": "Ondansetron"}, {"name": "Prochlorperazine"}, {"name": "Orlistat"}, {"name": "Sulfasalazine"}, {"name": "Racecadotril (Ecadotril)"}]},
                            {"class": "Dermatology", "drugs": [{"name": "Isotretinoin"}, {"name": "Tretinoin"}, {"name": "Permethrin"}, {"name": "Lindane"}, {"name": "Benzyl Benzoate"}, {"name": "Crotamiton"}, {"name": "Imiquimod"}, {"name": "Bacitracin"}]},
                            {"class": "Antidotes & Other", "drugs": [{"name": "Acetylcysteine", "antidoteFor": "Paracetamol Overdose"}, {"name": "Naloxone", "antidoteFor": "Opioid Overdose"}, {"name": "Flumazenil", "antidoteFor": "Benzodiazepine Overdose"}, {"name": "Pralidoxime", "antidoteFor": "Organophosphate Poisoning (Cholinesterase Reactivator)"}, {"name": "Atropine"}, {"name": "Sodium Thiosulphate"}, {"name": "Hydroxocobalamin", "antidoteFor": "Cyanide Poisoning"}, {"name": "Disulfiram"}, {"name": "Fomepizole", "antidoteFor": "Methanol/Ethylene Glycol Poisoning"}, {"name": "Mesna"}, {"name": "Auranofin"}, {"name": "Riluzole"}, {"name": "Varenicline"}, {"name": "Sibutramine"}, {"name": "Lorcaserin"}, {"name": "Papaverine"}, {"name": "Sildenafil"}, {"name": "Tadalafil"}, {"name": "Vardenafil"}, {"name": "Aldosterone"}, {"name": "Barium Chloride"}, {"name": "Calcium Chloride"}]}
                        ]
                    }
                ]
            }
        ];

        const drugIndexContainer = document.getElementById('drugIndex');
        const searchInput = document.getElementById('searchInput');
        const clearBtn = document.getElementById('clearBtn');
        const noResults = document.getElementById('noResults');

        let allSearchableElements = [];
        let allContentElements = [];

        function buildDrugIndex(data) {
            let html = '';
            data.forEach(system => {
                html += `<details><summary>${system.system}<span class="summary-icon"><svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" /></svg></span></summary><div class="content-box">`;
                system.categories.forEach(category => {
                    if (category.subcategories && category.subcategories.length > 0) {
                        html += `<details class="mt-2"><summary>${category.name}<span class="summary-icon"><svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" /></svg></span></summary><div class="content-box">`;
                        category.subcategories.forEach(subcat => {
                            html += `<p class="drug-class">${subcat.class}</p>`;
                            
                            if (subcat.classSideEffects && subcat.classSideEffects.length > 0) {
                                html += `<div class="side-effects-box info-box"><p class="side-effects-title info-title">Common Class Side Effects:</p><ul class="side-effects-list info-list">`;
                                subcat.classSideEffects.forEach(effect => { html += `<li>${effect}</li>`; });
                                html += `</ul></div>`;
                            }

                            html += `<ul class="drug-list">`;
                            subcat.drugs.forEach(drug => {
                                const drugObj = (typeof drug === 'string') ? { name: drug } : drug;
                                html += `<li><div class="drug-item-container"><div class="drug-display-line">${drugObj.name}`;
                                if (drugObj.doc) {
                                    html += `<span class="doc-tag reason-tag">DOC</span><span class="reason-text">for ${drugObj.doc}</span>`;
                                }
                                if (drugObj.antidoteFor) {
                                    html += `<span class="antidote-tag reason-tag">Antidote</span><span class="reason-text">for ${drugObj.antidoteFor}</span>`;
                                }
                                html += `</div>`;

                                if (drugObj.otherIndications && drugObj.otherIndications.length > 0) {
                                    html += `<div class="indications-box info-box"><p class="indications-title info-title">Other Indications:</p><ul class="indications-list info-list">`;
                                    drugObj.otherIndications.forEach(indication => { html += `<li>${indication}</li>`; });
                                    html += `</ul></div>`;
                                }

                                if (drugObj.sideEffects && drugObj.sideEffects.length > 0) {
                                    html += `<div class="side-effects-box info-box" style="margin-left: 0; margin-top: 0.5rem;"><p class="side-effects-title info-title">Specific Side Effects:</p><ul class="side-effects-list info-list">`;
                                    drugObj.sideEffects.forEach(effect => { html += `<li>${effect}</li>`; });
                                    html += `</ul></div>`;
                                }
                                html += `</div></li>`;
                            });
                            html += `</ul>`;
                        });
                        html += `</div></details>`;
                    }
                });
                html += `</div></details>`;
            });
            drugIndexContainer.innerHTML = html;
        }

        function initializeSearch() {
            allSearchableElements = Array.from(drugIndexContainer.querySelectorAll('summary, .drug-class, .drug-list li'));
            allContentElements = Array.from(drugIndexContainer.querySelectorAll('details, .drug-class, .drug-list li, .drug-item-container, .info-box'));
            allSearchableElements.forEach(el => el.setAttribute('data-original-html', el.innerHTML));
            
            searchInput.addEventListener('input', performSearch);
            clearBtn.addEventListener('click', () => clearSearch(false));
        }
        
        function performSearch() {
            const query = searchInput.value.toLowerCase().trim();
            clearSearch(true);

            if (!query) return;

            let matchesFound = 0;
            allContentElements.forEach(el => { el.style.display = 'none'; });

            allSearchableElements.forEach(element => {
                const originalHTML = element.getAttribute('data-original-html');
                const text = element.textContent.toLowerCase();

                if (text.includes(query)) {
                    matchesFound++;
                    
                    const regex = new RegExp(`(${query.replace(/[-\/\\^$*+?.()|[\]{}]/g, '\\$&')})`, 'gi');
                    try {
                        element.innerHTML = originalHTML.replace(regex, `<span class="highlight">$1</span>`);
                    } catch (e) {
                        element.innerHTML = originalHTML;
                    }

                    let current = element;
                    while (current && current !== drugIndexContainer) {
                        if (current.style) {
                           current.style.display = (current.tagName === 'LI') ? 'flex' : 'block';
                        }
                        if (current.tagName === 'DETAILS') {
                            current.open = true;
                        }
                        current = current.parentElement;
                    }

                    if (element.tagName === 'SUMMARY' || element.classList.contains('drug-class')) {
                        const container = element.closest('details, .content-box');
                        container.querySelectorAll('details, .drug-class, .drug-list, li, .info-box').forEach(child => {
                            child.style.display = (child.tagName === 'LI') ? 'flex' : 'block';
                            if(child.tagName === 'DETAILS') child.open = true;
                        });
                    }
                }
            });
            noResults.classList.toggle('hidden', matchesFound > 0);
        }

        function clearSearch(isPartialReset = false) {
            if (!isPartialReset) {
                searchInput.value = '';
            }
            allSearchableElements.forEach(el => {
                if (el.hasAttribute('data-original-html')) {
                    el.innerHTML = el.getAttribute('data-original-html');
                }
            });
            allContentElements.forEach(el => {
                el.style.display = '';
                if (el.tagName === 'DETAILS') {
                    el.open = false;
                }
            });
            noResults.classList.add('hidden');
        }

        buildDrugIndex(drugData);
        initializeSearch();
    });
    </script>

</body>
</html>
