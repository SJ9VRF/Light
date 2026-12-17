# LIGHT — Lifecycle dossier

Educational simulation · Deterministic offline workflow

Case: LIGHT-DEMO-001 | Revision 1 | 24/24 stages

## Invention discovery
Mode: workflow | Agent role: Discovery agent | Revision: 1

```json
{
  "title": "Adaptive robotic gripper",
  "problem": "Variable object compliance and unexpected slip can cause grasp failure.",
  "users": "Robotics engineers developing adaptive manipulation systems.",
  "solution": "A sensor-driven gripper combines contact feedback with uncertainty-calibrated slip prediction."
}
```



## Invention disclosure
Mode: workflow | Agent role: Disclosure agent | Revision: 1

```json
{
  "caseId": "LIGHT-DEMO-001",
  "disclosure": {
    "title": "Adaptive robotic gripper",
    "problem": "Variable object compliance and unexpected slip can cause grasp failure.",
    "users": "Robotics engineers developing adaptive manipulation systems.",
    "solution": "A sensor-driven gripper combines contact feedback with uncertainty-calibrated slip prediction.",
    "constraints": "Hypothetical example; no empirical performance or patentability claim.",
    "status": "Illustrative public example only"
  },
  "checklist": [
    "Document contributors and dates with counsel",
    "Preserve original technical disclosure",
    "Do not include unpublished or employer-proprietary material in this demo"
  ]
}
```



## Feature decomposition
Mode: computed | Agent role: Analyst | Revision: 1

```json
{
  "features": [
    {
      "id": "F1",
      "value": "Tactile sensor",
      "terms": [
        "tactile",
        "sensor"
      ]
    },
    {
      "id": "F2",
      "value": "Gripping force control",
      "terms": [
        "gripp",
        "force",
        "control"
      ]
    },
    {
      "id": "F3",
      "value": "Slip feedback",
      "terms": [
        "slip",
        "feedback"
      ]
    },
    {
      "id": "F4",
      "value": "Uncertainty-calibrated slip prediction",
      "terms": [
        "uncertainty",
        "calibrat",
        "slip",
        "prediction"
      ]
    }
  ]
}
```



## Prior-art review set
Mode: computed | Agent role: Retrieval planner | Revision: 1

```json
{
  "queryPlan": [
    "Tactile sensor",
    "Gripping force control",
    "Slip feedback",
    "Uncertainty-calibrated slip prediction"
  ],
  "selected": [
    {
      "id": "US20240001540A1",
      "title": "Robot and gripping force control",
      "date": "2024-01-04",
      "url": "https://patents.google.com/patent/US20240001540A1/en",
      "section": "Claim 1",
      "summary": "A finger-mounted tactile sensor measures contact force. The controller selects between motor-derived drive force and measured pressing force to regulate the gripper.",
      "origin": "Curated paraphrase"
    },
    {
      "id": "US20260200103A1",
      "title": "Robotic gripper with reconfigurable fingers",
      "date": "2026-07-16",
      "url": "https://patents.google.com/patent/US20260200103A1/en",
      "section": "Description",
      "summary": "Tactile sensor signals can dynamically regulate cable tension, adjust gripping force or gesture, and provide force or slip feedback during grasping.",
      "origin": "Curated paraphrase"
    },
    {
      "id": "US20260183954A1",
      "title": "Proximity and tactile synergistic perception system",
      "date": "2026-07-02",
      "url": "https://patents.google.com/patent/US20260183954A1/en",
      "section": "Abstract",
      "summary": "An adaptive grasping system combines proximity sensor arrays, flexible transparent fingertips, a three-finger robotic gripper, a controller and a host computer.",
      "origin": "Curated paraphrase"
    }
  ],
  "cutoff": null,
  "scope": "Curated supplied titles and paraphrases; no live search"
}
```

https://patents.google.com/patent/US20240001540A1/en
https://patents.google.com/patent/US20260200103A1/en
https://patents.google.com/patent/US20260183954A1/en

## Technical overlap audit
Mode: computed | Agent role: Skeptic | Revision: 1

```json
{
  "version": "2.0.0",
  "mode": "offline deterministic evidence audit",
  "cutoff": null,
  "features": 4,
  "reference_count": 3,
  "excluded": [],
  "rows": [
    {
      "id": "F1",
      "feature": "Tactile sensor",
      "terms": [
        "tactile",
        "sensor"
      ],
      "matches": [
        {
          "id": "US20240001540A1",
          "matched": [
            "tactile",
            "sensor"
          ],
          "missing": [],
          "coverage": 1,
          "passages": [
            "A finger-mounted tactile sensor measures contact force."
          ],
          "warning": ""
        },
        {
          "id": "US20260183954A1",
          "matched": [
            "tactile",
            "sensor"
          ],
          "missing": [],
          "coverage": 1,
          "passages": [
            "Proximity and tactile synergistic perception system",
            "An adaptive grasping system combines proximity sensor arrays, flexible transparent fingertips, a three-finger robotic gripper, a controller and a host computer."
          ],
          "warning": ""
        },
        {
          "id": "US20260200103A1",
          "matched": [
            "tactile",
            "sensor"
          ],
          "missing": [],
          "coverage": 1,
          "passages": [
            "Tactile sensor signals can dynamically regulate cable tension, adjust gripping force or gesture, and provide force or slip feedback during grasping."
          ],
          "warning": ""
        }
      ],
      "status": "All terms found",
      "bestReferences": [
        "US20240001540A1",
        "US20260183954A1",
        "US20260200103A1"
      ],
      "unionCoverage": 1,
      "review": "Review full passages and claim context; term co-occurrence does not establish disclosure."
    },
    {
      "id": "F2",
      "feature": "Gripping force control",
      "terms": [
        "gripp",
        "force",
        "control"
      ],
      "matches": [
        {
          "id": "US20240001540A1",
          "matched": [
            "gripp",
            "force",
            "control"
          ],
          "missing": [],
          "coverage": 1,
          "passages": [
            "Robot and gripping force control",
            "A finger-mounted tactile sensor measures contact force.",
            "The controller selects between motor-derived drive force and measured pressing force to regulate the gripper."
          ],
          "warning": ""
        },
        {
          "id": "US20260200103A1",
          "matched": [
            "gripp",
            "force"
          ],
          "missing": [
            "control"
          ],
          "coverage": 0.6666666666666666,
          "passages": [
            "Tactile sensor signals can dynamically regulate cable tension, adjust gripping force or gesture, and provide force or slip feedback during grasping."
          ],
          "warning": ""
        },
        {
          "id": "US20260183954A1",
          "matched": [],
          "missing": [
            "gripp",
            "force",
            "control"
          ],
          "coverage": 0,
          "passages": [],
          "warning": ""
        }
      ],
      "status": "All terms found",
      "bestReferences": [
        "US20240001540A1"
      ],
      "unionCoverage": 1,
      "review": "Review full passages and claim context; term co-occurrence does not establish disclosure."
    },
    {
      "id": "F3",
      "feature": "Slip feedback",
      "terms": [
        "slip",
        "feedback"
      ],
      "matches": [
        {
          "id": "US20260200103A1",
          "matched": [
            "slip",
            "feedback"
          ],
          "missing": [],
          "coverage": 1,
          "passages": [
            "Tactile sensor signals can dynamically regulate cable tension, adjust gripping force or gesture, and provide force or slip feedback during grasping."
          ],
          "warning": ""
        },
        {
          "id": "US20240001540A1",
          "matched": [],
          "missing": [
            "slip",
            "feedback"
          ],
          "coverage": 0,
          "passages": [],
          "warning": ""
        },
        {
          "id": "US20260183954A1",
          "matched": [],
          "missing": [
            "slip",
            "feedback"
          ],
          "coverage": 0,
          "passages": [],
          "warning": ""
        }
      ],
      "status": "All terms found",
      "bestReferences": [
        "US20260200103A1"
      ],
      "unionCoverage": 1,
      "review": "Review full passages and claim context; term co-occurrence does not establish disclosure."
    },
    {
      "id": "F4",
      "feature": "Uncertainty-calibrated slip prediction",
      "terms": [
        "uncertainty",
        "calibrat",
        "slip",
        "prediction"
      ],
      "matches": [
        {
          "id": "US20260200103A1",
          "matched": [
            "slip"
          ],
          "missing": [
            "uncertainty",
            "calibrat",
            "prediction"
          ],
          "coverage": 0.25,
          "passages": [
            "Tactile sensor signals can dynamically regulate cable tension, adjust gripping force or gesture, and provide force or slip feedback during grasping."
          ],
          "warning": ""
        },
        {
          "id": "US20240001540A1",
          "matched": [],
          "missing": [
            "uncertainty",
            "calibrat",
            "slip",
            "prediction"
          ],
          "coverage": 0,
          "passages": [],
          "warning": ""
        },
        {
          "id": "US20260183954A1",
          "matched": [],
          "missing": [
            "uncertainty",
            "calibrat",
            "slip",
            "prediction"
          ],
          "coverage": 0,
          "passages": [],
          "warning": ""
        }
      ],
      "status": "Some terms found",
      "bestReferences": [
        "US20260200103A1"
      ],
      "unionCoverage": 0.25,
      "review": "Investigate absent terms and equivalent terminology in additional references."
    }
  ],
  "ranked": [
    {
      "id": "US20260200103A1",
      "score": 0.7291666666666666,
      "allFeatureTerms": false
    },
    {
      "id": "US20240001540A1",
      "score": 0.5,
      "allFeatureTerms": false
    },
    {
      "id": "US20260183954A1",
      "score": 0.25,
      "allFeatureTerms": false
    }
  ],
  "references": [
    {
      "id": "US20240001540A1",
      "title": "Robot and gripping force control",
      "date": "2024-01-04",
      "url": "https://patents.google.com/patent/US20240001540A1/en",
      "section": "Claim 1",
      "summary": "A finger-mounted tactile sensor measures contact force. The controller selects between motor-derived drive force and measured pressing force to regulate the gripper.",
      "origin": "Curated paraphrase"
    },
    {
      "id": "US20260200103A1",
      "title": "Robotic gripper with reconfigurable fingers",
      "date": "2026-07-16",
      "url": "https://patents.google.com/patent/US20260200103A1/en",
      "section": "Description",
      "summary": "Tactile sensor signals can dynamically regulate cable tension, adjust gripping force or gesture, and provide force or slip feedback during grasping.",
      "origin": "Curated paraphrase"
    },
    {
      "id": "US20260183954A1",
      "title": "Proximity and tactile synergistic perception system",
      "date": "2026-07-02",
      "url": "https://patents.google.com/patent/US20260183954A1/en",
      "section": "Abstract",
      "summary": "An adaptive grasping system combines proximity sensor arrays, flexible transparent fingertips, a three-finger robotic gripper, a controller and a host computer.",
      "origin": "Curated paraphrase"
    }
  ],
  "review_scope": "Term matching against selected titles and supplied or paraphrased text only.",
  "limitations": [
    "No live patent search, model inference or legal determination.",
    "Exact token coverage is descriptive, not a probability or claim entailment.",
    "Publication cutoff is a display filter, not a legal prior-art date analysis.",
    "Missing terms do not establish novelty; matching terms do not establish disclosure.",
    "User-provided references are unverified."
  ]
}
```
- Coverage is normalized term overlap, not semantic equivalence, disclosure or legal novelty.
https://patents.google.com/patent/US20240001540A1/en
https://patents.google.com/patent/US20260200103A1/en
https://patents.google.com/patent/US20260183954A1/en

## Novelty review questions
Mode: computed | Agent role: Novelty reviewer | Revision: 1

```json
{
  "questions": [
    {
      "feature": "Tactile sensor",
      "featureId": "F1",
      "best": "All terms found",
      "referenceIds": [
        "US20240001540A1",
        "US20260183954A1",
        "US20260200103A1"
      ],
      "investigate": "Review full passages and claim context; term co-occurrence does not establish disclosure."
    },
    {
      "feature": "Gripping force control",
      "featureId": "F2",
      "best": "All terms found",
      "referenceIds": [
        "US20240001540A1"
      ],
      "investigate": "Review full passages and claim context; term co-occurrence does not establish disclosure."
    },
    {
      "feature": "Slip feedback",
      "featureId": "F3",
      "best": "All terms found",
      "referenceIds": [
        "US20260200103A1"
      ],
      "investigate": "Review full passages and claim context; term co-occurrence does not establish disclosure."
    },
    {
      "feature": "Uncertainty-calibrated slip prediction",
      "featureId": "F4",
      "best": "Some terms found",
      "referenceIds": [
        "US20260200103A1"
      ],
      "investigate": "Investigate absent terms and equivalent terminology in additional references."
    }
  ],
  "result": "Unresolved: expert review required"
}
```



## Inventive-step questions
Mode: simulation | Agent role: Inventive-step reviewer | Revision: 1

```json
{
  "referencePair": [
    "US20260200103A1",
    "US20240001540A1"
  ],
  "questions": [
    "What problem would motivate combining the selected teachings?",
    "Would the proposed combination have been predictable?",
    "What evidence supports the claimed technical distinction?",
    "Are there alternative implementations or experiments?"
  ],
  "featureFocus": "Uncertainty-calibrated slip prediction",
  "result": "No obviousness conclusion"
}
```
- Illustrative review questions only; no legal analysis.
https://www.uspto.gov/patents/basics/apply

## Patentability triage
Mode: simulation | Agent role: Review coordinator | Revision: 1

```json
{
  "checklist": [
    {
      "topic": "Subject matter and utility",
      "question": "Identify technical function and applicable jurisdictional requirements."
    },
    {
      "topic": "Novelty and inventive step",
      "question": "Review complete references and relevant dates."
    },
    {
      "topic": "Written description and enablement",
      "question": "Confirm support for every proposed feature."
    },
    {
      "topic": "Inventorship and rights",
      "question": "Have counsel confirm inventors, ownership and disclosure constraints."
    }
  ],
  "disposition": "Human review required"
}
```

https://www.uspto.gov/patents/basics/apply

## Filing strategy
Mode: simulation | Agent role: Strategy planner | Revision: 1

```json
{
  "route": "US utility + evaluate PCT",
  "markets": "United States; international options for counsel review",
  "plan": [
    "Confirm application type and priority facts with counsel",
    "Prepare review package",
    "Evaluate international search and national/regional phase requirements with counsel"
  ],
  "status": "Planning only; no filing recommendation"
}
```

https://www.uspto.gov/patents/basics/patent-process-overview
https://www.wipo.int/en/web/pct-system/faqs/faqs

## Claim engineering
Mode: workflow | Agent role: Claim composer | Revision: 1

```json
{
  "claimText": "1. An illustrative adaptive robotic gripper system comprising: tactile sensor; gripping force control; slip feedback; uncertainty-calibrated slip prediction.\n2. The system of claim 1, further specifying operation of uncertainty-calibrated slip prediction.",
  "featureLinks": [
    {
      "claim": "1",
      "featureId": "F1",
      "feature": "Tactile sensor"
    },
    {
      "claim": "1",
      "featureId": "F2",
      "feature": "Gripping force control"
    },
    {
      "claim": "1",
      "featureId": "F3",
      "feature": "Slip feedback"
    },
    {
      "claim": "1",
      "featureId": "F4",
      "feature": "Uncertainty-calibrated slip prediction"
    }
  ],
  "supportCheck": "Check exact disclosure support, claim dependency and scope with a qualified patent professional."
}
```
- Draft skeleton, not a filing-ready or legally reviewed claim.


## Specification drafting
Mode: workflow | Agent role: Document composer | Revision: 1

```json
{
  "sections": {
    "title": "Adaptive robotic gripper",
    "abstract": "A sensor-driven gripper combines contact feedback with uncertainty-calibrated slip prediction.",
    "background": "Variable object compliance and unexpected slip can cause grasp failure.",
    "summary": "A sensor-driven gripper combines contact feedback with uncertainty-calibrated slip prediction.",
    "description": "Example only: describe sensor placement, control loop, confidence calibration and safety fallback.",
    "features": [
      {
        "id": "F1",
        "value": "Tactile sensor",
        "terms": [
          "tactile",
          "sensor"
        ]
      },
      {
        "id": "F2",
        "value": "Gripping force control",
        "terms": [
          "gripp",
          "force",
          "control"
        ]
      },
      {
        "id": "F3",
        "value": "Slip feedback",
        "terms": [
          "slip",
          "feedback"
        ]
      },
      {
        "id": "F4",
        "value": "Uncertainty-calibrated slip prediction",
        "terms": [
          "uncertainty",
          "calibrat",
          "slip",
          "prediction"
        ]
      }
    ],
    "claims": "1. An illustrative adaptive robotic gripper system comprising: tactile sensor; gripping force control; slip feedback; uncertainty-calibrated slip prediction.\n2. The system of claim 1, further specifying operation of uncertainty-calibrated slip prediction.",
    "drawings": "Illustrative placeholders; prepare and verify formal figures."
  },
  "status": "Template draft, requires technical and legal review"
}
```



## Filing package
Mode: simulation | Agent role: Docket coordinator | Revision: 1

```json
{
  "caseId": "LIGHT-DEMO-001",
  "route": "US utility + evaluate PCT",
  "filingDate": "2027-01-15",
  "checklist": [
    "Specification draft",
    "Claim draft",
    "Drawing placeholders",
    "Inventorship, ownership and priority review",
    "Official forms and current fees require external verification"
  ],
  "status": "Simulated application prepared; NOT submitted"
}
```

https://www.uspto.gov/patents/basics/patent-process-overview

## Publication & docket
Mode: simulation | Agent role: Docket coordinator | Revision: 1

```json
{
  "caseId": "LIGHT-DEMO-001",
  "filingDate": "2027-01-15",
  "publicationDate": "2028-07-15",
  "state": "Hypothetical publication; not official record",
  "next": "Examination or other office communication"
}
```

https://www.uspto.gov/patents/basics/patent-process-overview

## Office action simulation
Mode: simulation | Agent role: Examiner simulator | Revision: 1

```json
{
  "label": "MOCK OFFICE ACTION — NOT FROM ANY PATENT OFFICE",
  "noticeDate": "2028-10-01",
  "issue": "Combination of references / obviousness question",
  "illustrativeReference": "US20260200103A1",
  "claims": "Illustrative claim 1",
  "review": "Read the full record; no actual rejection or official deadline."
}
```

https://www.uspto.gov/patents/basics/apply

## Response & amendment
Mode: simulation | Agent role: Response planner | Revision: 1

```json
{
  "draftResponse": "Review whether the supplied references disclose the particular feature combination. Identify written-description support before considering an amendment.",
  "amendment": "Consider specifying uncertainty-calibrated slip prediction only if supported by the original disclosure.",
  "originalClaim": "1. An illustrative adaptive robotic gripper system comprising: tactile sensor; gripping force control; slip feedback; uncertainty-calibrated slip prediction.\n2. The system of claim 1, further specifying operation of uncertainty-calibrated slip prediction.",
  "issue": "Combination of references / obviousness question",
  "status": "Simulated reply draft, not submitted",
  "review": [
    "Verify support in filing as originally submitted",
    "Do not introduce unsupported material",
    "Confirm response options and actual deadlines with counsel"
  ]
}
```

https://www.uspto.gov/patents/basics/apply

## Grant / refusal / continuation
Mode: simulation | Agent role: Decision simulator | Revision: 1

```json
{
  "outcome": "Hypothetical grant",
  "caseId": "LIGHT-DEMO-001",
  "grantDate": "2029-04-01",
  "granted": true,
  "status": "Simulation only; no official patent number or rights"
}
```

https://www.uspto.gov/patents/basics/patent-process-overview

## Portfolio & patent family
Mode: workflow | Agent role: Portfolio coordinator | Revision: 1

```json
{
  "assets": [
    {
      "caseId": "LIGHT-DEMO-001",
      "title": "Adaptive robotic gripper",
      "owner": "Demo Inventor (fictional)",
      "route": "US utility + evaluate PCT",
      "status": "Hypothetical grant"
    }
  ],
  "family": {
    "parent": "LIGHT-DEMO-001",
    "related": [],
    "ownerVerified": false
  },
  "status": "Local portfolio record; no ownership or legal-status verification"
}
```



## Monitoring & alerts
Mode: computed | Agent role: Monitoring planner | Revision: 1

```json
{
  "watchlist": [
    "Prototype competitor gripper offers tactile sensor and gripping force control."
  ],
  "rows": [
    {
      "feature": "Tactile sensor",
      "matched": [
        "tactile",
        "sensor"
      ],
      "missing": []
    },
    {
      "feature": "Gripping force control",
      "matched": [
        "gripp",
        "force",
        "control"
      ],
      "missing": []
    },
    {
      "feature": "Slip feedback",
      "matched": [],
      "missing": [
        "slip",
        "feedback"
      ]
    },
    {
      "feature": "Uncertainty-calibrated slip prediction",
      "matched": [],
      "missing": [
        "uncertainty",
        "calibrat",
        "slip",
        "prediction"
      ]
    }
  ],
  "alerts": [
    "Tactile sensor",
    "Gripping force control"
  ],
  "mode": "Supplied text only; no live surveillance or status updates"
}
```



## FTO & protection review
Mode: simulation | Agent role: Protection reviewer | Revision: 1

```json
{
  "featureQuestions": [
    {
      "feature": "Tactile sensor",
      "action": "Review relevant active patent claims, jurisdiction, scope and expiry with counsel."
    },
    {
      "feature": "Gripping force control",
      "action": "Review relevant active patent claims, jurisdiction, scope and expiry with counsel."
    },
    {
      "feature": "Slip feedback",
      "action": "Review relevant active patent claims, jurisdiction, scope and expiry with counsel."
    },
    {
      "feature": "Uncertainty-calibrated slip prediction",
      "action": "Review relevant active patent claims, jurisdiction, scope and expiry with counsel."
    }
  ],
  "context": [
    "Patentability and freedom to operate are different inquiries.",
    "Product matching and word overlap cannot determine infringement or FTO.",
    "No assertion of infringement, enforceability or clearance."
  ],
  "result": "Unresolved; expert analysis needed"
}
```



## Valuation scenarios
Mode: computed | Agent role: Economics calculator | Revision: 1

```json
{
  "assumptions": {
    "revenue": 500000,
    "royalty": 0.04,
    "discount": 0.12,
    "years": 5,
    "cost": 8000,
    "upfront": 10000
  },
  "cashflows": [
    {
      "year": 1,
      "royaltyRevenue": 20000,
      "net": 12000,
      "presentValue": 10714.285714285714
    },
    {
      "year": 2,
      "royaltyRevenue": 20000,
      "net": 12000,
      "presentValue": 9566.326530612243
    },
    {
      "year": 3,
      "royaltyRevenue": 20000,
      "net": 12000,
      "presentValue": 8541.36297376093
    },
    {
      "year": 4,
      "royaltyRevenue": 20000,
      "net": 12000,
      "presentValue": 7626.216940857973
    },
    {
      "year": 5,
      "royaltyRevenue": 20000,
      "net": 12000,
      "presentValue": 6809.1222686231895
    }
  ],
  "illustrativeNPV": 33257.31442814005,
  "units": "USD; hypothetical, not appraisal or forecast"
}
```
- Pure scenario arithmetic, no market data, comparables, likelihood of grant or forecast.


## Licensing & commercialization
Mode: workflow | Agent role: Commercial planner | Revision: 1

```json
{
  "commercialModel": "Non-exclusive (scenario)",
  "market": "Industrial robotics manufacturers",
  "hypotheticalRoyaltyRate": 0.04,
  "caseStatus": "Hypothetical grant",
  "scenarioOnly": true,
  "rightsStatus": "Hypothetically granted — no real rights",
  "review": [
    "Confirm rights and ownership before offering licenses",
    "Define scope, territory, term, field of use and consideration",
    "Obtain independent legal and commercial review"
  ]
}
```



## Maintenance & expiry
Mode: simulation | Agent role: Docket planner | Revision: 1

```json
{
  "basis": "Illustrative US utility grant date",
  "grantDate": "2029-04-01",
  "reminders": [
    {
      "milestone": "3.5-year",
      "illustrativeDate": "2032-10-01",
      "action": "Verify actual fee and deadline with official records"
    },
    {
      "milestone": "7.5-year",
      "illustrativeDate": "2036-10-01",
      "action": "Verify actual fee and deadline with official records"
    },
    {
      "milestone": "11.5-year",
      "illustrativeDate": "2040-10-01",
      "action": "Verify actual fee and deadline with official records"
    }
  ],
  "expiration": "Actual term depends on filing history and adjustments; not calculated."
}
```
- Illustrative schedule only; not a docketing system or deadline calculator for real matters.
https://www.uspto.gov/learning-and-resources/fees-and-payment/fees-payments-faqs
https://www.uspto.gov/patents/basics/patent-process-overview

## Follow-on inventions
Mode: simulation | Agent role: Family planner | Revision: 1

```json
{
  "concept": "Explore improved calibration across object categories.",
  "routes": [
    "US continuation",
    "Divisional application",
    "Continuation-in-part",
    "New application"
  ],
  "review": [
    "Check pendency, priority, disclosure support and jurisdiction with counsel",
    "Document new technical features before choosing a route"
  ],
  "status": "Planning only"
}
```

https://www.uspto.gov/patents/basics/apply

## Lifecycle audit & export
Mode: computed | Agent role: Aggregator | Revision: 1

```json
{
  "caseId": "LIGHT-DEMO-001",
  "revision": 1,
  "artifactCount": 24,
  "records": [
    {
      "stage": "Invention discovery",
      "artifact": "Intake brief",
      "mode": "workflow",
      "revision": 1,
      "review": "Local processing",
      "dependencies": []
    },
    {
      "stage": "Invention disclosure",
      "artifact": "Disclosure record",
      "mode": "workflow",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "discover"
      ]
    },
    {
      "stage": "Feature decomposition",
      "artifact": "Feature register",
      "mode": "computed",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "capture"
      ]
    },
    {
      "stage": "Prior-art review set",
      "artifact": "Search and source plan",
      "mode": "computed",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "decompose"
      ]
    },
    {
      "stage": "Technical overlap audit",
      "artifact": "Evidence matrix",
      "mode": "computed",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "references"
      ]
    },
    {
      "stage": "Novelty review questions",
      "artifact": "Review queue",
      "mode": "computed",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "overlap"
      ]
    },
    {
      "stage": "Inventive-step questions",
      "artifact": "Combination review",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "novelty"
      ]
    },
    {
      "stage": "Patentability triage",
      "artifact": "Counsel checklist",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "inventive"
      ]
    },
    {
      "stage": "Filing strategy",
      "artifact": "Route plan",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "patentability"
      ]
    },
    {
      "stage": "Claim engineering",
      "artifact": "Claim draft",
      "mode": "workflow",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "strategy"
      ]
    },
    {
      "stage": "Specification drafting",
      "artifact": "Draft specification",
      "mode": "workflow",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "claims",
        "capture"
      ]
    },
    {
      "stage": "Filing package",
      "artifact": "Simulated filing record",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "draft"
      ]
    },
    {
      "stage": "Publication & docket",
      "artifact": "Mock docket",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "filing"
      ]
    },
    {
      "stage": "Office action simulation",
      "artifact": "Mock office action",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "publication",
        "overlap",
        "claims"
      ]
    },
    {
      "stage": "Response & amendment",
      "artifact": "Response draft",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "office",
        "claims"
      ]
    },
    {
      "stage": "Grant / refusal / continuation",
      "artifact": "Outcome record",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "response"
      ]
    },
    {
      "stage": "Portfolio & patent family",
      "artifact": "Portfolio register",
      "mode": "workflow",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "decision"
      ]
    },
    {
      "stage": "Monitoring & alerts",
      "artifact": "Watchlist report",
      "mode": "computed",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "portfolio"
      ]
    },
    {
      "stage": "FTO & protection review",
      "artifact": "Protection review",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "monitor"
      ]
    },
    {
      "stage": "Valuation scenarios",
      "artifact": "Scenario analysis",
      "mode": "computed",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "fto"
      ]
    },
    {
      "stage": "Licensing & commercialization",
      "artifact": "Commercial plan",
      "mode": "workflow",
      "revision": 1,
      "review": "Local processing",
      "dependencies": [
        "valuation",
        "decision"
      ]
    },
    {
      "stage": "Maintenance & expiry",
      "artifact": "Reminder schedule",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "licensing"
      ]
    },
    {
      "stage": "Follow-on inventions",
      "artifact": "Follow-on review",
      "mode": "simulation",
      "revision": 1,
      "review": "Simulated",
      "dependencies": [
        "maintenance"
      ]
    }
  ],
  "approvals": [
    "filing",
    "response",
    "decision",
    "licensing",
    "maintenance"
  ],
  "limitations": [
    "No live model or patent database query.",
    "No legal, filing, examiner, grant, payment, monitoring or official-deadline action.",
    "Real-world patent and financial decisions require independent qualified review."
  ]
}
```



## Limitations
- Offline deterministic roles, not live LLM agents.
- Curated patent records; no comprehensive or live search.
- Legal, examination, filing, grant, protection, royalties and maintenance are educational scenarios and not legal/financial advice.