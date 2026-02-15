# Design Document: ShaadiBaazi

## Overview

ShaadiBaazi is an AI-powered wedding content management platform built entirely on AWS serverless architecture. The system automates the complete wedding content lifecycle: collection, organization, curation, and personalized delivery of 10,000+ photos and 50+ videos for Indian weddings.

### Core Value Proposition
- Reduce photo sorting time from 40 hours to under 5 minutes (99%+ time savings)
- Eliminate ₹50,000+ video editing costs through automated AI editing
- Provide personalized content packages for different family members
- Support 6 Indian languages for culturally appropriate communication

### Design Philosophy
1. **Serverless-First**: Leverage AWS Lambda, S3, and DynamoDB for automatic scaling and cost efficiency
2. **AI-Driven**: Use Amazon Rekognition, AWS Bedrock, and MediaConvert for intelligent automation
3. **Mobile-First**: Optimize for mobile uploads and 3G network conditions
4. **Event-Driven**: Process content asynchronously through EventBridge and Step Functions
5. **Multi-Tenant**: Support 100+ concurrent weddings with isolated data

### Technology Stack
- **Frontend**: React.js (web), React Native (mobile)
- **Backend**: Python with FastAPI
- **Storage**: Amazon S3 (media), DynamoDB (metadata)
- **AI/ML**: Rekognition, Bedrock (Claude 3.5 Sonnet), MediaConvert
- **Compute**: AWS Lambda (serverless functions)
- **API**: AWS API Gateway (REST)
- **Auth**: AWS Cognito
- **CDN**: Amazon CloudFront
- **Orchestration**: AWS Step Functions
- **Events**: Amazon EventBridge

## Architecture

### High-Level Architecture

The system follows a three-tier serverless architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  React Web   │  │ React Native │  │  Admin Panel │      │
│  │     App      │  │    Mobile    │  │  (Monitoring)│      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           AWS API Gateway (REST APIs)                │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  AWS Lambda Functions (Business Logic)              │   │
│  │  • Upload Processor  • Duplicate Detector           │   │
│  │  • Quality Analyzer  • Face Recognition             │   │
│  │  • Event Classifier  • Curation Orchestrator        │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  AWS Step Functions (Workflow Orchestration)        │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      AI/ML LAYER                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Amazon     │  │  AWS Bedrock │  │  Elemental   │      │
│  │ Rekognition  │  │   (Claude)   │  │MediaConvert  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                       DATA LAYER                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Amazon S3   │  │   DynamoDB   │  │ ElastiCache  │      │
│  │ (Media Store)│  │  (Metadata)  │  │  (Sessions)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Content Processing Pipeline

```
Upload → S3 Event → EventBridge → Lambda Pipeline
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
            Duplicate Detect    Quality Analysis    Face Detection
                    │                   │                   │
                    └───────────────────┼───────────────────┘
                                        ▼
                                Event Classification
                                        ▼
                                DynamoDB (Metadata)
                                        ▼
                            Curation Orchestrator
                                        ▼
                            Album Generation
                                        ▼
                            Multi-Format Export
```

### Data Flow

1. **Upload Phase**: Guest/Vendor → API Gateway → Lambda → S3 → EventBridge
2. **Processing Phase**: EventBridge → Lambda (parallel) → Rekognition/Bedrock → DynamoDB
3. **Curation Phase**: Manual Trigger → Step Functions → Lambda (sequential) → Results
4. **Delivery Phase**: API Request → Lambda → S3 Signed URLs → CloudFront → User


## Components and Interfaces

### Component 1: Content_Aggregator

**Purpose**: Collects photos and videos from multiple sources (QR codes, Instagram, WhatsApp, vendor uploads)

**Sub-Components**:
1. **QR_Code_Upload_Handler**
   - Generates unique QR codes per wedding/guest group
   - Handles mobile uploads via QR scanning
   - Associates uploads with guest identity

2. **Instagram_Hashtag_Monitor**
   - Polls Instagram Graph API every 5 minutes
   - Fetches posts with wedding-specific hashtag
   - Downloads media and metadata

3. **WhatsApp_Integration_Handler**
   - Receives uploads via WhatsApp Business API
   - Processes forwarded messages from WhatsApp groups
   - Extracts media from chat exports

4. **Vendor_Upload_Portal**
   - Provides credentials for professional photographers
   - Supports batch uploads (1000+ files)
   - Preserves EXIF metadata

**Interfaces**:

```python
class ContentAggregator:
    def upload_via_qr(self, wedding_id: str, guest_group: str, 
                      files: List[File]) -> UploadResult:
        """Upload content via QR code scan"""
        pass
    
    def monitor_instagram_hashtag(self, wedding_id: str, 
                                   hashtag: str) -> List[MediaItem]:
        """Poll Instagram for new posts with wedding hashtag"""
        pass
    
    def import_from_whatsapp(self, wedding_id: str, 
                             chat_export: File) -> UploadResult:
        """Import media from WhatsApp chat export"""
        pass
    
    def vendor_batch_upload(self, wedding_id: str, vendor_id: str,
                            files: List[File]) -> BatchUploadResult:
        """Handle bulk uploads from professional photographers"""
        pass
```

**AWS Services Used**:
- AWS Lambda (upload processing)
- API Gateway (REST endpoints)
- S3 (media storage)
- DynamoDB (upload metadata)
- SNS (upload notifications)

**Data Flow**:
```
Upload Source → API Gateway → Lambda (validation) → S3 (storage) 
→ DynamoDB (metadata) → EventBridge (trigger processing)
```


### Component 2: Duplicate_Detector

**Purpose**: Identifies and removes duplicate photos with 95%+ accuracy

**Algorithm**:
- Perceptual hashing (pHash) for near-duplicate detection
- Image fingerprinting using AWS Rekognition
- Pixel-level comparison for exact duplicates
- Metadata comparison (timestamp, camera, location)

**Process**:
1. Extract image hash using Rekognition
2. Compare against existing hashes in DynamoDB
3. If similarity > 95%, flag as duplicate
4. Retain highest quality version (resolution + clarity)
5. Mark duplicates in metadata (soft delete)

**Interfaces**:

```python
class DuplicateDetector:
    def compute_image_hash(self, photo_id: str) -> str:
        """Generate perceptual hash for photo"""
        pass
    
    def find_duplicates(self, wedding_id: str, 
                        photo_id: str) -> List[DuplicateMatch]:
        """Find duplicate photos with similarity scores"""
        pass
    
    def resolve_duplicates(self, duplicates: List[DuplicateMatch]) -> str:
        """Keep highest quality version, mark others as duplicates"""
        pass
```

**AWS Services Used**:
- AWS Lambda (hash computation)
- Amazon Rekognition (image similarity)
- DynamoDB (hash storage)

**Performance**: Process 1 photo in < 500ms, batch process 1000 photos in < 2 minutes


### Component 3: Quality_Analyzer

**Purpose**: Evaluates photo quality and filters low-quality images

**Quality Metrics**:

1. **Sharpness Score (0-100)**:
   - Uses Laplacian variance for blur detection
   - Threshold: Score < 30 = blurry

2. **Lighting Score (0-100)**:
   - Analyzes brightness histogram
   - Detects underexposure and overexposure
   - Threshold: Score < 40 = poorly lit

3. **Composition Score (0-100)**:
   - Rule of thirds analysis
   - Face centering detection
   - Subject prominence

4. **Closed Eyes Detection**:
   - Uses Rekognition facial landmark detection
   - Eye openness ratio calculation
   - Flags if primary subjects have closed eyes

**Interfaces**:

```python
class QualityAnalyzer:
    def analyze_quality(self, photo_id: str) -> QualityMetrics:
        """Analyze photo and return quality scores"""
        pass
    
    def detect_blur(self, photo_id: str) -> float:
        """Calculate sharpness score (0-100)"""
        pass
    
    def analyze_lighting(self, photo_id: str) -> float:
        """Calculate lighting score (0-100)"""
        pass
    
    def detect_closed_eyes(self, photo_id: str) -> bool:
        """Check if primary subjects have closed eyes"""
        pass
    
    def compute_overall_score(self, metrics: QualityMetrics) -> float:
        """Compute overall quality score (0-100)"""
        pass

@dataclass
class QualityMetrics:
    sharpness_score: float
    lighting_score: float
    composition_score: float
    has_closed_eyes: bool
    overall_score: float
```

**AWS Services Used**:
- Amazon Rekognition (face detection, quality assessment)
- AWS Lambda (custom scoring algorithms)

**Output**: Overall Quality Score (0-100), individual metric scores, filter recommendation


### Component 4: Face_Recognition_Engine

**Purpose**: Identifies and groups photos by individuals with 90%+ accuracy

**Process**:
1. **Face Detection**: Rekognition detects all faces in photo, extracts face bounding boxes and landmarks, stores face embeddings (128-dimensional vectors)
2. **Face Clustering**: Groups similar face embeddings using DBSCAN clustering algorithm, creates initial "Unknown Person X" clusters
3. **Face Labeling**: User labels one face per person, system propagates label to all similar faces with 85%+ confidence
4. **Face Search**: Query by person name, returns all photos containing that person, sorted by face size (prominence)

**Interfaces**:

```python
class FaceRecognitionEngine:
    def detect_faces(self, photo_id: str) -> List[Face]:
        """Detect all faces in a photo"""
        pass
    
    def cluster_faces(self, wedding_id: str) -> List[PersonCluster]:
        """Group similar faces into person clusters"""
        pass
    
    def label_person(self, face_id: str, person_name: str, 
                     relationship: str) -> PersonLabelResult:
        """Label a face and propagate to similar faces"""
        pass
    
    def search_by_person(self, wedding_id: str, 
                         person_id: str) -> List[Photo]:
        """Find all photos containing a specific person"""
        pass

@dataclass
class Face:
    face_id: str
    photo_id: str
    embedding: List[float]  # 128-dimensional vector
    bounding_box: BoundingBox
    confidence: float
    landmarks: Dict[str, Point]

@dataclass
class PersonCluster:
    cluster_id: str
    face_count: int
    representative_face_id: str
    person_id: Optional[str]
    person_name: Optional[str]
```

**AWS Services Used**:
- Amazon Rekognition (face detection, face search)
- DynamoDB (face embeddings, person mappings)

**Performance**: Face detection 1-2 seconds per photo, face search < 100ms per query


### Component 5: Event_Classifier

**Purpose**: Categorizes content by wedding ceremony type

**Classification Methods**:

1. **Timestamp-based Classification**:
   - Uses photo EXIF timestamp
   - Maps to wedding schedule provided by user
   - Accuracy: 90% if schedule is accurate

2. **Visual Scene Classification**:
   - Uses Rekognition scene detection
   - Identifies decorations, attire, activities
   - Example: Orange/yellow decor + turmeric = Haldi ceremony

3. **Cultural Pattern Recognition**:
   - Bedrock analyzes scene characteristics
   - Recognizes regional traditions
   - North Indian: Varmala, Pheras, Bidaai
   - South Indian: Thali tying, Saptapadi, Oonjal

**Event Categories**:
- Pre-Wedding: Engagement, Mehendi, Sangeet, Haldi
- Main Wedding: Baraat, Varmala, Pheras/Saptapadi, Vidaai/Bidaai
- Post-Wedding: Reception, Religious ceremonies
- Regional Specific: Chooda ceremony, Oonjal, Mala Badal

**Interfaces**:

```python
class EventClassifier:
    def classify_by_timestamp(self, photo_id: str, 
                              wedding_schedule: WeddingSchedule) -> EventType:
        """Classify photo based on timestamp and schedule"""
        pass
    
    def classify_by_visual_analysis(self, photo_id: str) -> EventType:
        """Classify photo using scene detection"""
        pass
    
    def classify_by_cultural_context(self, photo_id: str, 
                                      region: str) -> EventType:
        """Classify using cultural pattern recognition"""
        pass
    
    def classify_photo(self, photo_id: str) -> ClassificationResult:
        """Classify photo using all methods and return best match"""
        pass

@dataclass
class ClassificationResult:
    event_type: EventType
    confidence: float
    method_used: str
    requires_confirmation: bool
```

**AWS Services Used**:
- Amazon Rekognition (scene detection, label detection)
- AWS Bedrock (cultural understanding, context analysis)
- DynamoDB (event metadata)


### Component 6: AI_Curator

**Purpose**: Selects best photos from thousands of images

**Curation Algorithm**:

1. **Quality Filtering (Phase 1)**:
   - Remove photos with Quality Score < 50
   - Remove photos with closed eyes (primary subjects)
   - Remove duplicates (keep best version)

2. **Diversity Selection (Phase 2)**:
   - Ensure coverage across all events (20% each event minimum)
   - Ensure all key people appear (bride, groom, immediate family)
   - Balance between posed and candid shots (60% candid, 40% posed)

3. **Emotional Scoring (Phase 3)**:
   - Rekognition detects emotions (HAPPY, SURPRISED, CALM)
   - Prioritize high-emotion moments (smiles, laughter, tears of joy)
   - Emotional score: 0-100

4. **Composition Scoring (Phase 4)**:
   - Rule of thirds compliance
   - Subject prominence
   - Background cleanliness

5. **Final Selection (Phase 5)**:
   - Combined score: (Quality × 0.3) + (Emotional × 0.4) + (Composition × 0.3)
   - Sort by score
   - Select top N photos based on user preference (default 200)

**User Preferences**:
- Album size: Small (50), Medium (100), Large (200), Extra Large (500)
- Style preference: More candid vs More posed
- People priority: List of VIPs who must appear

**Interfaces**:

```python
class AICurator:
    def curate_photos(self, wedding_id: str, 
                      preferences: CurationPreferences) -> CurationResult:
        """Curate best photos from all uploaded content"""
        pass
    
    def filter_by_quality(self, wedding_id: str) -> List[str]:
        """Remove low-quality photos"""
        pass
    
    def ensure_diversity(self, photo_ids: List[str]) -> List[str]:
        """Ensure coverage across events and people"""
        pass
    
    def score_emotions(self, photo_id: str) -> float:
        """Calculate emotional score (0-100)"""
        pass
    
    def compute_final_scores(self, photo_ids: List[str]) -> Dict[str, float]:
        """Compute combined scores for all photos"""
        pass

@dataclass
class CurationPreferences:
    album_size: int  # 50, 100, 200, 500
    style_preference: str  # "candid", "posed", "balanced"
    priority_people: List[str]  # person_ids that must appear
    
@dataclass
class CurationResult:
    selected_photo_ids: List[str]
    scores: Dict[str, float]
    coverage_stats: Dict[str, int]  # photos per event
    processing_time_seconds: float
```

**AWS Services Used**:
- Amazon Rekognition (emotion detection, face detection)
- AWS Lambda (scoring algorithms)
- DynamoDB (scores storage)

**Performance**: Curate 10,000 photos in < 10 minutes, 90%+ user satisfaction


### Component 7: Video_Editor

**Purpose**: Automatically creates highlight films and social media videos

**Video Processing Pipeline**:

1. **Scene Detection**:
   - MediaConvert analyzes video
   - Detects scene changes (shot boundaries)
   - Identifies key moments (high motion, audio peaks)

2. **Moment Selection**:
   - Rekognition Video detects people, emotions
   - Selects clips with high emotional intensity
   - Prioritizes key ceremonies (varmala, pheras, etc.)
   - Duration: 2-5 seconds per clip

3. **Music Synchronization**:
   - Selects background music from licensed library
   - Detects beat patterns
   - Synchronizes cuts to musical beats
   - Adjusts clip duration for rhythm

4. **Editing Assembly**:
   - Arranges clips chronologically
   - Adds transitions (crossfade, dissolve, wipe)
   - Applies color grading for consistency
   - Adds text overlays (names, dates, quotes)

5. **Format Generation**:
   - 10-minute highlight film (cinematic)
   - 2-minute teaser (social sharing)
   - 30-second Instagram reel (9:16)
   - 60-second YouTube short (9:16)
   - Platform-specific: YouTube (16:9), Instagram (9:16), Square (1:1)

**Interfaces**:

```python
class VideoEditor:
    def create_highlight_film(self, wedding_id: str, 
                              duration_minutes: int = 10) -> VideoResult:
        """Create cinematic highlight film"""
        pass
    
    def create_teaser(self, wedding_id: str) -> VideoResult:
        """Create 2-minute teaser video"""
        pass
    
    def create_social_reel(self, wedding_id: str, 
                           platform: str) -> VideoResult:
        """Create platform-specific short video"""
        pass
    
    def detect_key_moments(self, video_id: str) -> List[VideoMoment]:
        """Identify key moments in raw footage"""
        pass
    
    def synchronize_to_music(self, clips: List[VideoClip], 
                             music_track: str) -> EditedVideo:
        """Synchronize video cuts to musical beats"""
        pass

@dataclass
class VideoMoment:
    start_time: float
    end_time: float
    moment_type: str  # "ceremony", "emotion", "dance", "speech"
    intensity_score: float
    
@dataclass
class VideoResult:
    video_id: str
    s3_key: str
    duration_seconds: float
    format: str  # "16:9", "9:16", "1:1"
    resolution: str  # "1080p", "720p", "480p"
    processing_time_seconds: float
```

**AWS Services Used**:
- AWS Elemental MediaConvert (video processing, editing, transcoding)
- Amazon Rekognition Video (scene analysis, emotion detection)
- S3 (video storage)
- Lambda (workflow orchestration)
- Step Functions (multi-stage processing)

**Video Specifications**:
- Output: H.264 codec, AAC audio
- Resolutions: 1080p (primary), 720p (social), 480p (WhatsApp)
- Bitrate: Adaptive based on platform

**Performance**: 1 hour raw footage → 10 minutes processing time


### Component 8: Album_Generator

**Purpose**: Creates personalized photo albums for different recipients

**Personalization Logic**:

1. **Recipient Identification**:
   - Bride's Family: Parents, siblings, grandparents (bride's side)
   - Groom's Family: Parents, siblings, grandparents (groom's side)
   - Couple: Bride + Groom
   - Extended Family: Aunts, uncles, cousins
   - Friends: Bride's friends, groom's friends, mutual friends

2. **Photo Selection per Recipient**:
   - Priority 1: Photos where recipient appears (via face recognition)
   - Priority 2: Photos of ceremonies relevant to recipient's side
   - Priority 3: General highlight photos

3. **Album Composition**:
   - Cover page with recipient names
   - Event-wise sections (Mehendi, Sangeet, etc.)
   - 15-30 photos per event (based on recipient)
   - Final page: Thank-you message

4. **Format Options**:
   - PDF (printable, 300 DPI)
   - Digital album (web gallery)
   - Google Photos album
   - Video slideshow (with music)

**Interfaces**:

```python
class AlbumGenerator:
    def generate_personalized_albums(self, wedding_id: str, 
                                      recipients: List[Recipient]) -> List[Album]:
        """Generate personalized albums for all recipients"""
        pass
    
    def select_photos_for_recipient(self, wedding_id: str, 
                                     recipient: Recipient) -> List[str]:
        """Select photos relevant to specific recipient"""
        pass
    
    def create_pdf_album(self, album_id: str) -> str:
        """Generate printable PDF album"""
        pass
    
    def create_digital_gallery(self, album_id: str) -> str:
        """Create web-based photo gallery"""
        pass
    
    def export_to_google_photos(self, album_id: str) -> str:
        """Export album to Google Photos"""
        pass

@dataclass
class Recipient:
    recipient_id: str
    name: str
    relationship: str  # "bride_family", "groom_family", "couple", "friend"
    side: str  # "bride", "groom", "mutual"
    person_ids: List[str]  # face recognition person IDs
    
@dataclass
class Album:
    album_id: str
    recipient: Recipient
    photo_ids: List[str]
    cover_photo_id: str
    format: str  # "pdf", "digital", "video"
    s3_key: str
```

**AWS Services Used**:
- AWS Lambda (album assembly)
- AWS Bedrock (caption generation, thank-you messages)
- S3 (album storage)

**Album Specifications**:
- Page size: A4 (8.5" x 11")
- Layout: 1-4 photos per page (adaptive)
- Resolution: 300 DPI for print, 72 DPI for digital


### Component 9: Invitation_Generator

**Purpose**: Creates multi-language digital wedding invitations

**Generation Process**:

1. **Input Collection**:
   - Wedding details: Date, time, venue, events
   - Couple names (in multiple languages)
   - Family names and titles
   - Religious/cultural symbols preference

2. **Language Adaptation**:
   - Bedrock translates content to 6 languages
   - Preserves cultural honorifics (Shri, Kumari, Thiru, etc.)
   - Adapts date format (DD/MM/YYYY for Indian format)

3. **Template Selection**:
   - Formal (traditional design with borders)
   - Modern (minimalist, clean)
   - Regional (culturally specific motifs)

4. **Format Generation**:
   - PDF (printable invitation card)
   - JPEG/PNG (WhatsApp sharing)
   - Video invitation (30-60 seconds with animation)
   - Instagram Story (9:16 with swipe-up)
   - WhatsApp Status (duration-optimized)

5. **QR Code Embedding**:
   - Generates unique QR code for photo upload
   - Links to: shaadibazi.app/wedding/{weddingId}/upload
   - Embeds QR in invitation design

**Interfaces**:

```python
class InvitationGenerator:
    def generate_invitation(self, wedding_id: str, 
                            details: WeddingDetails,
                            languages: List[str]) -> List[Invitation]:
        """Generate invitations in multiple languages"""
        pass
    
    def translate_content(self, content: str, 
                          target_language: str) -> str:
        """Translate invitation content to target language"""
        pass
    
    def generate_qr_code(self, wedding_id: str, 
                         guest_group: str) -> str:
        """Generate QR code for guest uploads"""
        pass
    
    def create_video_invitation(self, wedding_id: str, 
                                language: str) -> str:
        """Create animated video invitation"""
        pass

@dataclass
class WeddingDetails:
    couple_names: Dict[str, str]  # language -> names
    wedding_date: datetime
    venue: str
    events: List[EventDetails]
    family_names: Dict[str, str]
    cultural_symbols: List[str]
    
@dataclass
class Invitation:
    invitation_id: str
    language: str
    format: str  # "pdf", "jpeg", "png", "video"
    s3_key: str
    qr_code_embedded: bool
```

**AWS Services Used**:
- AWS Bedrock (content generation, translation)
- Amazon Translate (fallback for languages)
- Lambda (generation orchestration)
- S3 (invitation storage)

**Supported Languages**: Hindi, English, Tamil, Telugu, Bengali, Marathi


### Component 10: Message_Generator

**Purpose**: Creates personalized thank-you messages for guests

**Generation Process**:

1. **Guest Data Analysis**:
   - Identify photos where guest appears
   - Determine which events guest attended
   - Find memorable moments with guest

2. **Message Personalization**:
   - Bedrock generates unique message per guest
   - Includes specific references:
     - "Your dance performance at Sangeet was amazing!"
     - "Thank you for joining us from [city]"
   - Tone: Warm, personal, culturally appropriate

3. **Photo Attachment**:
   - Select 2-5 best photos featuring the guest
   - Prioritize photos where guest is prominent
   - Include group photos with couple + guest

4. **Multi-Channel Delivery**:
   - WhatsApp message with attached photos
   - Email (HTML formatted with embedded photos)
   - SMS (text only with link to photos)

**Message Template**:
```
Dear {Guest_Name},

{Personalized_Opening}

Thank you so much for being part of our special day. {Specific_Memory_Reference}.

We've attached some photos featuring you from the celebration. 
We hope these bring back wonderful memories!

With love and gratitude,
{Bride_Name} & {Groom_Name}

[Attached: {N} photos]
```

**Interfaces**:

```python
class MessageGenerator:
    def generate_thank_you_messages(self, wedding_id: str) -> List[ThankYouMessage]:
        """Generate personalized messages for all guests"""
        pass
    
    def analyze_guest_participation(self, wedding_id: str, 
                                     guest_id: str) -> GuestAnalysis:
        """Analyze guest's photos and event attendance"""
        pass
    
    def select_photos_for_guest(self, wedding_id: str, 
                                guest_id: str) -> List[str]:
        """Select 2-5 best photos featuring the guest"""
        pass
    
    def send_message(self, message: ThankYouMessage, 
                     channel: str) -> DeliveryResult:
        """Send message via WhatsApp, email, or SMS"""
        pass

@dataclass
class GuestAnalysis:
    guest_id: str
    photo_count: int
    events_attended: List[str]
    memorable_moments: List[str]
    
@dataclass
class ThankYouMessage:
    message_id: str
    guest_id: str
    guest_name: str
    message_text: str
    language: str
    attached_photo_ids: List[str]
    delivery_channels: List[str]
```

**AWS Services Used**:
- AWS Bedrock (message generation)
- Amazon Comprehend (sentiment analysis)
- SNS (message delivery)
- SES (email delivery)


## Data Models

### DynamoDB Tables

#### Table 1: Weddings

```python
{
    "weddingId": "string (PK)",
    "coupleName": "string",
    "brideFamily": ["string"],
    "groomFamily": ["string"],
    "events": [
        {
            "eventType": "string",
            "eventDate": "ISO8601",
            "venue": "string"
        }
    ],
    "createdAt": "ISO8601",
    "status": "enum [ACTIVE, COMPLETED, ARCHIVED]",
    "subscription": "enum [FREE, PREMIUM, PRO]",
    "contentStats": {
        "photoCount": "number",
        "videoCount": "number",
        "guestCount": "number"
    }
}
```

**Indexes**:
- Primary Key: weddingId
- GSI: status-createdAt-index

#### Table 2: Photos

```python
{
    "photoId": "string (PK)",
    "weddingId": "string (GSI)",
    "s3Key": "string",
    "s3Bucket": "string",
    "uploadedBy": "string",
    "uploadSource": "enum [QR, INSTAGRAM, WHATSAPP, VENDOR]",
    "uploadTimestamp": "ISO8601",
    "photoTimestamp": "ISO8601",
    "eventType": "string (GSI)",
    "qualityScore": "number",
    "emotionalScore": "number",
    "compositionScore": "number",
    "overallScore": "number",
    "isSelected": "boolean",
    "faceIds": ["string"],
    "metadata": {
        "camera": "string",
        "resolution": "string",
        "fileSize": "number",
        "format": "string"
    },
    "processingStatus": "enum [UPLOADED, PROCESSING, COMPLETED, FAILED]",
    "tags": ["string"]
}
```

**Indexes**:
- Primary Key: photoId
- GSI: weddingId-eventType-index
- GSI: weddingId-uploadTimestamp-index
- GSI: weddingId-overallScore-index

#### Table 3: Videos

```python
{
    "videoId": "string (PK)",
    "weddingId": "string (GSI)",
    "s3Key": "string",
    "duration": "number",
    "resolution": "string",
    "format": "string",
    "uploadedBy": "string",
    "uploadTimestamp": "ISO8601",
    "processingStatus": "enum [UPLOADED, PROCESSING, COMPLETED, FAILED]",
    "highlights": [
        {
            "startTime": "number",
            "endTime": "number",
            "momentType": "string",
            "score": "number"
        }
    ]
}
```

**Indexes**:
- Primary Key: videoId
- GSI: weddingId-uploadTimestamp-index

#### Table 4: Faces

```python
{
    "faceId": "string (PK)",
    "weddingId": "string (GSI)",
    "photoId": "string",
    "personId": "string (GSI)",
    "embedding": ["number"],  # 128-dimensional vector
    "confidence": "number",
    "boundingBox": {
        "x": "number",
        "y": "number",
        "width": "number",
        "height": "number"
    },
    "landmarks": "object"
}
```

**Indexes**:
- Primary Key: faceId
- GSI: weddingId-personId-index
- GSI: photoId-index

#### Table 5: Persons

```python
{
    "personId": "string (PK)",
    "weddingId": "string (GSI)",
    "name": "string",
    "relationship": "enum [BRIDE, GROOM, BRIDE_FAMILY, GROOM_FAMILY, FRIEND, VENDOR]",
    "side": "enum [BRIDE, GROOM, MUTUAL]",
    "photoCount": "number",
    "contactInfo": {
        "phone": "string",
        "email": "string"
    }
}
```

**Indexes**:
- Primary Key: personId
- GSI: weddingId-relationship-index

#### Table 6: Albums

```python
{
    "albumId": "string (PK)",
    "weddingId": "string (GSI)",
    "recipientType": "enum [BRIDE_FAMILY, GROOM_FAMILY, COUPLE, CUSTOM]",
    "recipientName": "string",
    "photoIds": ["string"],
    "coverPhotoId": "string",
    "generatedAt": "ISO8601",
    "format": "enum [PDF, DIGITAL, VIDEO]",
    "s3Key": "string",
    "downloadCount": "number"
}
```

**Indexes**:
- Primary Key: albumId
- GSI: weddingId-recipientType-index

#### Table 7: GuestUploads

```python
{
    "uploadSessionId": "string (PK)",
    "weddingId": "string (GSI)",
    "guestName": "string",
    "guestGroup": "enum [BRIDE_SIDE, GROOM_SIDE, FRIENDS, COLLEAGUES]",
    "qrCodeId": "string",
    "photoCount": "number",
    "uploadTimestamp": "ISO8601"
}
```

**Indexes**:
- Primary Key: uploadSessionId
- GSI: weddingId-uploadTimestamp-index
- TTL: Delete records after 90 days

## API Specification

POST /api/v1/weddings/{weddingId}/upload
Content-Type: multipart/form-data

Request:
{
  "files": [File],
  "guestGroup": "bride_side",
  "metadata": {
    "uploadSource": "QR"
  }
}

Response:
{
  "uploadId": "uuid",
  "photoIds": ["uuid1", "uuid2"],
  "status": "processing",
  "estimatedCompletion": "2024-01-15T10:30:00Z"
}

## AWS SERVICE CONFIGURATIONS

### AWS Lambda Functions Configuration:

**PhotoUploadProcessor**
- Runtime: Python 3.11
- Memory: 1024 MB
- Timeout: 30 seconds
- Environment Variables:
  - S3_BUCKET_NAME
  - DYNAMODB_TABLE_NAME
- IAM Permissions:
  - s3:PutObject
  - dynamodb:PutItem
  - rekognition:DetectFaces
- Concurrency: 100
- Trigger: S3 PUT event

### S3 Bucket Structure:
```
shaadibazi-content/
├── uploads/{weddingId}/photos/
├── uploads/{weddingId}/videos/
├── processed/{weddingId}/thumbnails/
├── albums/{weddingId}/
└── temp/
```

**Lifecycle Policies:**
- Move to Glacier after 90 days
- Delete temp files after 7 days


## Deployment Strategy

### Infrastructure as Code:
- **Tool**: AWS CDK (Python)
- **Stacks**: 
  - NetworkStack (VPC, subnets)
  - StorageStack (S3, DynamoDB)
  - ComputeStack (Lambda functions)
  - FrontendStack (CloudFront, S3 static hosting)

### Environments:
- **Development**: Single region, minimal resources
- **Staging**: Production-like, limited scale
- **Production**: Multi-region (Mumbai + Singapore)

### CI/CD Pipeline:
GitHub → CodePipeline → CodeBuild → SAM Deploy → Production

### Deployment Commands:
```bash
# Install dependencies
npm install -g aws-cdk
pip install -r requirements.txt

# Deploy to staging
cdk deploy --all --profile staging

# Deploy to production (requires approval)
cdk deploy --all --profile production
```

## COST ESTIMATION 

## Cost Estimation (100 Weddings/Month)

### Storage Costs:
- S3 Standard: $200 (10 TB @ $0.023/GB)
- S3 Glacier: $40 (for archives)
- DynamoDB: $50 (on-demand)
**Subtotal: $290**

### Compute Costs:
- Lambda: $150 (10M invocations)
- Step Functions: $25 (100K transitions)
**Subtotal: $175**

### AI/ML Costs:
- Rekognition: $300 (100K images @ $0.001)
- Bedrock: $100 (1M tokens @ $0.00002)
- MediaConvert: $200 (100 hours @ $2/hour)
**Subtotal: $600**

### Data Transfer:
- CloudFront: $150
- S3 Transfer: $50
**Subtotal: $200**

### Total Monthly Cost: $1,265
### Cost per Wedding: $12.65
### Pricing to User: ₹2,999 ($36)
### Gross Margin: 65%


## DEMO SCENARIO 

## Demo Scenario (7-Minute Presentation)

### Sample Data:
- 100 wedding photos (pre-prepared)
- 10-minute video footage
- 15 tagged people (bride, groom, families)
- 3 events: Mehendi, Sangeet, Wedding

### Demo Flow:

**Minute 0-1: Problem**
- Show chaos: "10,000 photos, 40 hours of sorting"
- Display costs: "₹50,000 for editing"

**Minute 1-2: Upload**
- Upload 50 photos via web interface
- Show QR code scan on mobile (video demo)
- Real-time progress bar

**Minute 2-3: AI Processing**
- Show: "Analyzing quality..."
- Show: "Detecting faces..."
- Show: "Classifying events..."
- Results: 30 Mehendi, 20 Sangeet

**Minute 3-4: Curation**
- Click "Curate" button
- AI selects best 30 photos
- Show before/after quality scores

**Minute 4-5: Face Recognition**
- Tag "Bride" in one photo
- System finds her in 25 other photos
- Generate personalized album

**Minute 5-6: Video Magic**
- Upload 2-min raw footage
- AI creates 30-sec highlight reel
- Play the result WITH MUSIC

**Minute 6-7: Multi-Language**
- Generate invitation in Hindi, Tamil, English
- Show side-by-side comparison
- Display thank-you messages

### Backup Plan:
- Pre-recorded video if live demo fails
- Screenshots of each step
- Sample outputs ready to show


## SECURITY ARCHITECTURE DETAILS

## Security Architecture

### Authentication Flow:
```
User → Cognito → JWT Token → API Gateway → Lambda
```

### Cognito Configuration:
- User Pool: email/phone authentication
- MFA: Optional SMS-based
- Password Policy: Min 8 chars, numbers + special chars
- Token Expiry: 1 hour (access), 7 days (refresh)

### Authorization Model (RBAC):

**Roles:**
- WeddingOwner: Full access to their wedding
- Photographer: Upload + view only
- Guest: Upload only via QR code
- Admin: System-wide access

**Permissions:**
```json
{
  "WeddingOwner": [
    "wedding:read",
    "wedding:update",
    "photos:*",
    "albums:*",
    "curation:*"
  ],
  "Photographer": [
    "photos:upload",
    "photos:read"
  ],
  "Guest": [
    "photos:upload"
  ]
}
```

### Data Encryption:
- **At Rest**: S3 SSE-S3, DynamoDB encryption enabled
- **In Transit**: TLS 1.3 enforced via API Gateway
- **Face Data**: Additional AES-256 encryption

### Content Safety:
- Rekognition DetectModerationLabels for inappropriate content
- Manual review queue for flagged content
- Automatic blocking of NSFW uploads


## PERFORMANCE OPTIMIZATION 

## Performance Optimization

### Caching Strategy:

**CloudFront CDN:**
- Cache static assets: 1 year TTL
- Cache thumbnails: 1 month TTL
- Cache-Control headers for images
- Geographic distribution (Mumbai, Singapore, Delhi)

**ElastiCache (Redis):**
- Cache wedding metadata: 1 hour TTL
- Cache face recognition results: 24 hours TTL
- Cache quality scores: 24 hours TTL
- Session management

**DynamoDB DAX:**
- Cache frequently accessed items
- Microsecond response times
- Read-heavy workloads

### Image Optimization:
- **Thumbnails**: 200x200px, JPEG quality 80
- **Preview**: 800x600px, JPEG quality 85
- **Full**: Original resolution, minimal compression
- **WebP format**: For supported browsers (30% smaller)

### Lambda Optimization:
- **Memory tuning**: Profile each function
- **Provisioned Concurrency**: For critical functions (5 instances)
- **Connection pooling**: Reuse DynamoDB connections
- **Warm-up**: Scheduled CloudWatch Events every 5 minutes

### Lazy Loading:
- Load images progressively
- Infinite scroll for photo galleries
- Blur placeholder while loading


## FAILURE HANDLING & DISASTER RECOVERY

## Disaster Recovery

### Backup Strategy:
- **S3**: Cross-region replication to Singapore
- **DynamoDB**: Point-in-time recovery (35 days)
- **RTO**: 1 hour (Recovery Time Objective)
- **RPO**: 5 minutes (Recovery Point Objective)

### Failure Scenarios:

**Scenario 1: Rekognition API Failure**
- Fallback: Skip face detection, continue processing
- Queue for retry when service recovers
- User notification: "Face recognition delayed"

**Scenario 2: S3 Outage**
- Fallback: Serve cached content from CloudFront
- Queue uploads for retry
- User notification: "Uploads will be processed shortly"

**Scenario 3: Lambda Throttling**
- Implement exponential backoff
- Use SQS for buffering requests
- Auto-scaling for concurrent executions

**Scenario 4: DynamoDB Throttling**
- On-demand provisioning (auto-scales)
- Implement client-side retry with jitter
- Use DAX for read-heavy queries

### Circuit Breaker Pattern:
- Detect failing services
- Stop sending requests after 5 consecutive failures
- Retry after 1 minute
- Gradual recovery


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Invitation Multi-Language Completeness

*For any* wedding details and any supported language (Hindi, English, Tamil, Telugu, Bengali, Marathi), generating an invitation should produce a properly formatted invitation containing all provided wedding events with their dates and venues.

**Validates: Requirements 1.2, 1.3**

### Property 2: Invitation Multi-Format Generation

*For any* generated invitation, the system should produce all required formats (PDF, JPEG, PNG, WhatsApp-optimized, Instagram Story) with embedded QR codes when requested.

**Validates: Requirements 1.4, 1.5**

### Property 3: Duplicate Resolution Quality Preservation

*For any* set of duplicate photos, the system should retain only the photo with the highest quality score and mark all others as duplicates.

**Validates: Requirements 2.5**

### Property 4: Quality Analysis Completeness

*For any* uploaded photo, the quality analysis should produce all required metrics: blur score, lighting score, composition score, closed eyes detection, and an overall score in the range [0, 100].

**Validates: Requirements 3.1, 13.5**

### Property 5: Closed Eyes Exclusion

*For any* photo where the primary subjects have closed eyes detected, the photo should be flagged for exclusion from curated selections.

**Validates: Requirements 3.2**

### Property 6: Low Quality Scoring

*For any* photo that is blurry (sharpness < 30) or poorly lit (lighting < 40), the overall quality score should be below 50.

**Validates: Requirements 3.3, 13.1, 13.2**

### Property 7: Emotion Analysis Application

*For any* photo containing faces, the AI curator should perform facial expression analysis and assign an emotional score.

**Validates: Requirements 3.4**

### Property 8: Curation Event Diversity

*For any* curated photo selection, photos should be distributed across all wedding events with minimum 10% representation per event (if photos exist for that event).

**Validates: Requirements 3.6**

### Property 9: Face Detection Execution

*For any* uploaded photo, the face recognition engine should perform face detection and extract all detected faces with their embeddings and bounding boxes.

**Validates: Requirements 4.1**

### Property 10: Face Label Propagation

*For any* face that is labeled with a person identity, all other faces with similarity confidence ≥ 85% should receive the same person label.

**Validates: Requirements 4.3**

### Property 11: Person Search Completeness

*For any* person search query, the system should return all photos where that person's face was detected with confidence ≥ 85%.

**Validates: Requirements 4.4**

### Property 12: Video Format Generation

*For any* uploaded video content, the video editor should generate all required formats: 10-minute highlight film, 2-minute teaser, 30-second Instagram reel (9:16), and YouTube video (16:9).

**Validates: Requirements 5.1, 5.2, 5.3, 5.4**

### Property 13: Video Moment Detection

*For any* video being processed, the video editor should perform scene detection and audio analysis to identify key moments.

**Validates: Requirements 5.6**

### Property 14: Album Type Completeness

*For any* wedding, generating personalized albums should create separate collections for bride's family, groom's family, and the couple.

**Validates: Requirements 6.1**

### Property 15: Family Album Prioritization

*For any* family album, photos where family members appear should have higher selection priority than photos where they don't appear.

**Validates: Requirements 6.2**

### Property 16: Person Photo Inclusion

*For any* person and any photo containing that person's face, the photo should be included in that person's personalized album package.

**Validates: Requirements 6.3**

### Property 17: Album Event Coverage

*For any* generated album, it should contain photos from all wedding events that have available photos.

**Validates: Requirements 6.4, 16.4**

### Property 18: Couple Album Quality Selection

*For any* couple's album, the included photos should be sorted by overall score with highest-rated photos selected first.

**Validates: Requirements 6.5**

### Property 19: Thank-You Message Uniqueness

*For any* set of guests, each generated thank-you message should have unique personalized text (no two messages should be identical).

**Validates: Requirements 7.1**

### Property 20: Thank-You Photo Attachment Count

*For any* guest who appears in photos, the thank-you message should attach between 2 and 5 photos featuring that guest.

**Validates: Requirements 7.2**

### Property 21: Thank-You Message Multi-Channel Formatting

*For any* generated thank-you message, the system should format it for all three delivery channels: WhatsApp, email, and SMS.

**Validates: Requirements 7.5**

### Property 22: Multi-Format Export Completeness

*For any* content export request, the system should generate all requested platform-specific formats with correct specifications (PDF for print, JPEG for photos, MP4 with H.264 for videos, 9:16 for Instagram, 16:9 for YouTube).

**Validates: Requirements 8.1, 8.2, 8.3, 8.6, 8.7**

### Property 23: WhatsApp Compression

*For any* content exported for WhatsApp, the file size should be smaller than the original while maintaining acceptable quality (quality score ≥ 60).

**Validates: Requirements 8.4**

### Property 24: Google Photos Organization

*For any* Google Photos export, content should be organized into separate albums by event type and sorted by date within each album.

**Validates: Requirements 8.5**

### Property 25: Event Classification Execution

*For any* uploaded photo, the event classifier should assign an event type using timestamp-based, visual analysis, or cultural context methods.

**Validates: Requirements 9.1**

### Property 26: Timestamp-Based Event Classification

*For any* photo with EXIF timestamp that falls within a scheduled event's time range, the photo should be classified to that event type.

**Validates: Requirements 9.2**

### Property 27: Visual Event Classification

*For any* photo being classified, the system should perform scene detection and use visual characteristics to determine event type.

**Validates: Requirements 9.3**

### Property 28: Classification Confidence Threshold

*For any* photo with event classification confidence < 70%, the system should flag it for user confirmation.

**Validates: Requirements 9.4**

### Property 29: Content Encryption at Rest

*For any* photo or video stored in S3, the content should be encrypted using server-side encryption.

**Validates: Requirements 11.1**

### Property 30: Content Deletion Completeness

*For any* deletion request, all associated data (photos, videos, metadata, face data, albums) should be permanently removed from all storage locations.

**Validates: Requirements 11.3**

### Property 31: Access Control Enforcement

*For any* content access request without valid authentication, the system should reject the request and return an authorization error.

**Validates: Requirements 11.4, 11.5**

### Property 32: Upload Retry on Failure

*For any* upload that fails due to network error, the system should queue it for automatic retry with exponential backoff.

**Validates: Requirements 12.4**

### Property 33: Quality Filtering in Curation

*For any* curated selection, photos flagged as low quality (overall score < 50) should be excluded from the final results.

**Validates: Requirements 13.4**

### Property 34: Vendor Credential Generation

*For any* authorized vendor, the system should generate unique upload credentials that are distinct from all other vendors.

**Validates: Requirements 14.1**

### Property 35: Vendor Content Tagging

*For any* content uploaded by a vendor, the photo metadata should be tagged with uploadSource = "VENDOR" and the vendor's identifier.

**Validates: Requirements 14.2**

### Property 36: Professional Content Prioritization

*For any* curation that includes professional content (vendor uploads), those photos should receive a priority boost in scoring.

**Validates: Requirements 14.3**

### Property 37: EXIF Metadata Preservation

*For any* vendor-uploaded photo, the original EXIF metadata should be preserved in the stored photo's metadata field.

**Validates: Requirements 14.5**

### Property 38: QR Code Uniqueness and Format Generation

*For any* set of guest groups, each group should receive a unique QR code, and each QR code should be available in both digital and printable formats.

**Validates: Requirements 15.1, 15.4**

### Property 39: QR Code Upload Association

*For any* content uploaded via QR code, the upload metadata should record the correct guest group and uploader identity.

**Validates: Requirements 15.2, 15.3**

### Property 40: Regional Tradition Recognition

*For any* wedding with specified region (North Indian, South Indian, Bengali, Punjabi, Gujarati, Marathi), the event classifier should recognize region-specific ceremonies and traditions.

**Validates: Requirements 16.1, 16.2**

### Property 41: Cultural Language Adaptation

*For any* invitation generated for a specific region, the content should use culturally appropriate honorifics and language patterns for that region.

**Validates: Requirements 16.3**

### Property 42: Cultural Moment Prioritization

*For any* curation that includes key cultural moments (Kanyadaan, Saptapadi, Varmala), those photos should receive higher emotional scores and priority in selection.

**Validates: Requirements 16.5**


## Error Handling

### Upload Errors

**Scenario**: Photo/video upload fails due to network issues, file size limits, or invalid format

**Handling**:
1. Return clear error message to user with specific reason
2. Queue failed upload for automatic retry (up to 3 attempts with exponential backoff)
3. Log error details to CloudWatch for monitoring
4. If all retries fail, notify user and provide manual retry option

**Error Codes**:
- `UPLOAD_NETWORK_ERROR`: Network connectivity issue
- `UPLOAD_FILE_TOO_LARGE`: File exceeds size limit (100MB for photos, 2GB for videos)
- `UPLOAD_INVALID_FORMAT`: Unsupported file format
- `UPLOAD_QUOTA_EXCEEDED`: Wedding storage quota exceeded

### Processing Errors

**Scenario**: AI processing fails (Rekognition, Bedrock, MediaConvert)

**Handling**:
1. Mark content with `processingStatus = FAILED`
2. Log detailed error to CloudWatch with service name and error code
3. Retry processing up to 2 times with 5-minute delay
4. If processing continues to fail, flag for manual review
5. Continue processing other content (don't block entire pipeline)

**Error Codes**:
- `PROCESSING_REKOGNITION_ERROR`: Face detection or quality analysis failed
- `PROCESSING_BEDROCK_ERROR`: Content generation failed
- `PROCESSING_MEDIACONVERT_ERROR`: Video editing failed
- `PROCESSING_TIMEOUT`: Processing exceeded time limit

### Authentication Errors

**Scenario**: User authentication fails or token expires

**Handling**:
1. Return `401 Unauthorized` with clear message
2. Redirect to login page for web app
3. Prompt for re-authentication in mobile app
4. Preserve user's current state/progress

**Error Codes**:
- `AUTH_INVALID_TOKEN`: JWT token is invalid or malformed
- `AUTH_TOKEN_EXPIRED`: JWT token has expired
- `AUTH_INSUFFICIENT_PERMISSIONS`: User lacks required permissions

### Data Consistency Errors

**Scenario**: DynamoDB write fails or S3 upload succeeds but metadata write fails

**Handling**:
1. Implement eventual consistency with retry logic
2. Use DynamoDB transactions for critical operations
3. Implement reconciliation job that runs hourly to detect orphaned S3 objects
4. Log inconsistencies for manual review

**Error Codes**:
- `DATA_WRITE_FAILED`: DynamoDB write operation failed
- `DATA_INCONSISTENT`: S3 and DynamoDB out of sync
- `DATA_TRANSACTION_FAILED`: DynamoDB transaction failed

### Rate Limiting

**Scenario**: User exceeds API rate limits

**Handling**:
1. Return `429 Too Many Requests` with `Retry-After` header
2. Implement exponential backoff on client side
3. Queue requests for processing when rate limit resets
4. Log rate limit violations for abuse detection

**Rate Limits**:
- Upload API: 100 requests/minute per user
- Search API: 50 requests/minute per user
- Curation API: 5 requests/hour per wedding (expensive operation)

### Graceful Degradation

**Scenario**: AWS service temporarily unavailable

**Handling**:
1. **Rekognition unavailable**: Skip face detection, continue with other processing
2. **Bedrock unavailable**: Use template-based content generation instead of AI
3. **MediaConvert unavailable**: Queue video processing for later
4. **S3 unavailable**: Return cached thumbnails, queue uploads for retry

### Error Monitoring and Alerting

**CloudWatch Alarms**:
- Lambda error rate > 5%
- API Gateway 5xx errors > 10 per minute
- DynamoDB throttling events > 5 per minute
- S3 upload failure rate > 10%

**SNS Notifications**:
- Critical errors sent to on-call engineer
- Daily error summary sent to development team
- Weekly error trends sent to product team


## Testing Strategy

### Dual Testing Approach

ShaadiBaazi requires both unit tests and property-based tests for comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs using randomized testing

Both testing approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Property-Based Testing

**Library**: Use `hypothesis` for Python or `fast-check` for TypeScript/JavaScript

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: shaadi-baazi, Property {number}: {property_text}`

**Example Property Test** (Python with hypothesis):

```python
from hypothesis import given, strategies as st
import pytest

# Feature: shaadi-baazi, Property 3: Duplicate Resolution Quality Preservation
@given(
    duplicates=st.lists(
        st.builds(Photo, 
                  photo_id=st.uuids(),
                  quality_score=st.floats(min_value=0, max_value=100)),
        min_size=2,
        max_size=10
    )
)
def test_duplicate_resolution_keeps_highest_quality(duplicates):
    """For any set of duplicate photos, system should retain only the highest quality version"""
    # Mark all photos as duplicates of each other
    duplicate_detector = DuplicateDetector()
    result = duplicate_detector.resolve_duplicates(duplicates)
    
    # Verify only one photo is kept
    assert len(result.kept_photos) == 1
    
    # Verify it's the highest quality one
    highest_quality = max(duplicates, key=lambda p: p.quality_score)
    assert result.kept_photos[0].photo_id == highest_quality.photo_id
    
    # Verify all others are marked as duplicates
    assert len(result.marked_duplicates) == len(duplicates) - 1
```

**Property Test Coverage**:

Each of the 42 correctness properties should have a corresponding property-based test:

1. **Invitation Properties (1-2)**: Test with random wedding details, languages, formats
2. **Duplicate Detection (3)**: Test with random sets of duplicate photos
3. **Quality Analysis (4-7)**: Test with generated photos of varying quality
4. **Face Recognition (9-11)**: Test with random face embeddings and similarity scores
5. **Video Processing (12-13)**: Test with random video metadata and durations
6. **Album Generation (14-18)**: Test with random photo sets and family structures
7. **Message Generation (19-21)**: Test with random guest lists and photo associations
8. **Export Formats (22-24)**: Test with random content and platform requirements
9. **Event Classification (25-28)**: Test with random timestamps and visual features
10. **Security (29-31)**: Test with random access patterns and authentication states
11. **Upload Handling (32)**: Test with random failure scenarios
12. **Quality Filtering (33)**: Test with random quality scores
13. **Vendor Management (34-37)**: Test with random vendor credentials and uploads
14. **QR Codes (38-39)**: Test with random guest groups and upload sessions
15. **Cultural Adaptation (40-42)**: Test with random regions and cultural contexts

### Unit Testing

**Focus Areas**:
- Specific examples that demonstrate correct behavior
- Edge cases (empty inputs, boundary values, null handling)
- Error conditions and exception handling
- Integration points between components

**Example Unit Tests**:

```python
def test_quality_analyzer_detects_blurry_photo():
    """Specific example: blurry photo should get low sharpness score"""
    analyzer = QualityAnalyzer()
    blurry_photo_id = "test-blurry-photo"
    
    metrics = analyzer.analyze_quality(blurry_photo_id)
    
    assert metrics.sharpness_score < 30
    assert metrics.overall_score < 50

def test_face_recognition_handles_no_faces():
    """Edge case: photo with no faces should return empty list"""
    engine = FaceRecognitionEngine()
    no_face_photo_id = "test-no-faces"
    
    faces = engine.detect_faces(no_face_photo_id)
    
    assert faces == []

def test_upload_handles_invalid_format():
    """Error condition: invalid file format should raise clear error"""
    aggregator = ContentAggregator()
    
    with pytest.raises(InvalidFormatError) as exc_info:
        aggregator.upload_via_qr(
            wedding_id="test-wedding",
            guest_group="bride_side",
            files=[File(name="test.txt", content=b"not an image")]
        )
    
    assert "Unsupported file format" in str(exc_info.value)
```

**Unit Test Coverage Goals**:
- 80% code coverage minimum
- 100% coverage for critical paths (upload, curation, face recognition)
- All error handling paths tested

### Integration Testing

**Test Scenarios**:
1. **End-to-End Upload Flow**: Upload photo → S3 → Lambda → Rekognition → DynamoDB
2. **Curation Pipeline**: Trigger curation → Quality analysis → Face detection → Event classification → Selection
3. **Album Generation**: Select photos → Generate PDF → Upload to S3 → Return signed URL
4. **Multi-Service Integration**: Bedrock + Rekognition + MediaConvert working together

**Tools**:
- AWS SAM Local for local Lambda testing
- LocalStack for local AWS service emulation
- Moto for mocking AWS services in tests

### Performance Testing

**Load Testing**:
- Simulate 500 concurrent uploads
- Test curation with 10,000 photos
- Test video processing with 1-hour footage
- Measure API response times under load

**Tools**:
- Apache JMeter or Locust for load generation
- CloudWatch metrics for monitoring
- X-Ray for distributed tracing

**Performance Benchmarks**:
- Photo upload: < 5 seconds per photo
- Curation (1000 photos): < 2 minutes
- Video editing (1 hour): < 10 minutes
- API response time: < 500ms (p95)

### Security Testing

**Test Areas**:
- Authentication bypass attempts
- Authorization boundary testing
- SQL injection (if using RDS)
- XSS and CSRF protection
- Rate limiting effectiveness
- Data encryption verification

**Tools**:
- OWASP ZAP for vulnerability scanning
- AWS Inspector for infrastructure security
- Manual penetration testing

### Test Automation

**CI/CD Pipeline**:
```
GitHub Push → CodePipeline → CodeBuild
    ↓
Run Unit Tests (pytest)
    ↓
Run Property Tests (hypothesis, 100 iterations)
    ↓
Run Integration Tests (LocalStack)
    ↓
Deploy to Staging
    ↓
Run E2E Tests (Selenium)
    ↓
Manual Approval
    ↓
Deploy to Production
```

**Test Execution**:
- Unit tests: Run on every commit (< 5 minutes)
- Property tests: Run on every commit (< 10 minutes)
- Integration tests: Run on every PR (< 15 minutes)
- E2E tests: Run before production deploy (< 30 minutes)
- Performance tests: Run weekly (< 2 hours)

### Test Data Management

**Synthetic Data Generation**:
- Use Faker library for generating wedding details
- Use PIL/Pillow for generating test images
- Use hypothesis strategies for random but valid data

**Test Fixtures**:
- Sample wedding with 100 photos (various events, people, quality)
- Sample video footage (10 minutes, multiple scenes)
- Sample guest list (50 guests, various relationships)

**Data Privacy**:
- Never use real wedding photos in tests without consent
- Anonymize any real data used for testing
- Use synthetic faces for face recognition tests

### Monitoring and Observability

**Metrics to Track**:
- Test pass rate over time
- Code coverage trends
- Property test failure patterns
- Performance benchmark trends

**Dashboards**:
- Test execution dashboard (pass/fail, duration)
- Coverage dashboard (per component)
- Performance dashboard (benchmark trends)

### Test Maintenance

**Best Practices**:
- Keep tests fast (unit tests < 100ms each)
- Keep tests isolated (no shared state)
- Keep tests deterministic (no flaky tests)
- Update tests when requirements change
- Delete obsolete tests

**Review Process**:
- All new code requires tests
- PRs must maintain or improve coverage
- Failing tests block deployment
- Property test failures investigated immediately

