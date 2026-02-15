# Requirements Document: ShaadiBaazi

## Introduction

ShaadiBaazi is an AI-powered wedding content management platform designed to automate the entire wedding content lifecycle for Indian weddings. The system addresses the challenge of managing 10,000+ photos and 50+ videos scattered across multiple devices by providing automated collection, intelligent curation, personalized album generation, and multi-format content delivery.

The platform is built entirely on AWS infrastructure, leveraging:
Amazon Rekognition for face detection and photo quality analysis
AWS Bedrock (Claude) for content generation and personalization
AWS Elemental MediaConvert for automated video editing
Amazon S3 for scalable media storage
Amazon DynamoDB for metadata management
AWS Lambda for serverless processing pipelines
This AWS-first approach ensures scalability, reliability, and cost-effectiveness.

## Glossary

- **ShaadiBaazi_System**: The complete AI-powered wedding content management platform
- **Content_Aggregator**: Component responsible for collecting photos and videos from multiple sources
- **AI_Curator**: Component that analyzes and selects the best photos using quality metrics
- **Face_Recognition_Engine**: Component that identifies and groups photos by individuals
- **Video_Editor**: Component that automatically creates highlight films and social media content
- **Album_Generator**: Component that creates personalized photo collections for different recipients
- **Invitation_Generator**: Component that creates multi-language digital wedding invitations
- **Message_Generator**: Component that creates personalized thank-you messages
- **Quality_Analyzer**: Sub-component that evaluates photo quality (blur, lighting, closed eyes)
- **Duplicate_Detector**: Sub-component that identifies and removes duplicate photos
- **Event_Classifier**: Sub-component that categorizes content by wedding ceremony type
- **Content_Package**: A personalized collection of photos/videos for a specific recipient group
- **Wedding_Event**: A specific ceremony (Mehendi, Sangeet, Haldi, Wedding, Reception)
- **Guest**: An individual attending the wedding who may upload or receive content
- **Vendor**: A photographer or videographer providing professional content
- **Couple**: The bride and groom who are the primary users and content owners

## Requirements

### Requirement 1: Multi-Language Digital Invitation Generation

**User Story:** As a couple getting married, I want to generate digital wedding invitations in multiple Indian languages, so that I can send culturally appropriate invitations to all my guests.

#### Acceptance Criteria

1. WHERE the multi-language feature is enabled, THE Invitation_Generator SHALL support Hindi, English, Tamil, Telugu, Bengali, and Marathi languages
2. WHEN a user provides wedding details (names, date, venue, events), THE Invitation_Generator SHALL create a formatted invitation in the selected language
3. WHEN generating an invitation, THE Invitation_Generator SHALL include all wedding events (Mehendi, Sangeet, Haldi, Wedding, Reception) with dates and venues
4. WHEN an invitation is created, THE Invitation_Generator SHALL generate it in PDF, JPEG, PNG, WhatsApp-optimized, and Instagram Story formats
5. WHEN a user requests QR code generation, THE Invitation_Generator SHALL embed a unique QR code linking to the wedding content collection page

### Requirement 2: Real-Time Content Aggregation

**User Story:** As a couple, I want to automatically collect photos and videos from all guests and vendors during the wedding, so that I don't miss any moments captured by attendees.

#### Acceptance Criteria

1. WHEN a guest scans a QR code, THE Content_Aggregator SHALL enable direct photo and video uploads from their mobile device
2. WHEN content is uploaded via Instagram hashtag, THE Content_Aggregator SHALL monitor and import all posts with the wedding-specific hashtag
3. WHEN content is shared via WhatsApp, THE Content_Aggregator SHALL provide a dedicated number or link for direct imports
4. WHEN duplicate photos are detected, THE Duplicate_Detector SHALL identify them with 95% or greater accuracy
5. WHEN duplicates are identified, THE Content_Aggregator SHALL retain only the highest quality version
6. WHEN content is uploaded, THE ShaadiBaazi_System SHALL process and store each photo within 5 seconds
7. WHEN bulk uploads occur, THE Content_Aggregator SHALL support 500 or more concurrent uploads without degradation

### Requirement 3: AI-Powered Photo Curation

**User Story:** As a couple, I want the system to automatically select the best photos from thousands of images, so that I don't spend 40+ hours manually sorting through them.

#### Acceptance Criteria

1. WHEN photos are uploaded, THE Quality_Analyzer SHALL evaluate each photo for blur, lighting quality, and closed eyes
2. WHEN a photo has closed eyes, THE Quality_Analyzer SHALL flag it for exclusion from curated selections
3. WHEN a photo is poorly lit or blurry, THE Quality_Analyzer SHALL assign it a low quality score
4. WHEN analyzing emotional moments, THE AI_Curator SHALL use facial expression analysis to identify joyful, emotional, and significant moments
5. WHEN curating from 10,000 photos, THE AI_Curator SHALL select the best photos and complete processing within 10 minutes
6. WHEN selecting best photos, THE AI_Curator SHALL ensure representation across all wedding events and key participants
7. WHEN curation is complete, THE AI_Curator SHALL achieve 90% or greater accuracy in selecting photos that users would manually choose

### Requirement 4: Face Recognition and Organization

**User Story:** As a couple, I want the system to automatically identify and group photos by person, so that I can easily find all photos of specific family members or friends.

#### Acceptance Criteria

1. WHEN photos are uploaded, THE Face_Recognition_Engine SHALL detect and extract all faces in each photo
2. WHEN faces are detected, THE Face_Recognition_Engine SHALL group photos by individual with 90% or greater accuracy
3. WHEN a user labels a face, THE Face_Recognition_Engine SHALL apply that identity to all other photos containing the same person
4. WHEN searching for a person, THE ShaadiBaazi_System SHALL return all photos containing that individual
5. WHEN organizing by person, THE Face_Recognition_Engine SHALL handle variations in lighting, angles, and traditional wedding attire

### Requirement 5: Automated Video Editing

**User Story:** As a couple, I want the system to automatically create highlight films and social media videos, so that I can save ₹50,000+ on professional video editing costs.

#### Acceptance Criteria

1. WHEN video content is uploaded, THE Video_Editor SHALL create a 10-minute highlight film with music and transitions
2. WHEN creating social media content, THE Video_Editor SHALL generate a 2-minute teaser video
3. WHEN creating Instagram content, THE Video_Editor SHALL generate 30-second reels in 9:16 aspect ratio
4. WHEN creating YouTube content, THE Video_Editor SHALL export videos in 16:9 aspect ratio
5. WHEN processing 1 hour of raw video, THE Video_Editor SHALL complete editing within 10 minutes
6. WHEN selecting video clips, THE Video_Editor SHALL identify key moments using scene detection and audio analysis
7. WHEN adding music, THE Video_Editor SHALL synchronize transitions with musical beats

### Requirement 6: Personalized Album Generation

**User Story:** As a couple, I want to automatically create different photo albums for bride's family, groom's family, and ourselves, so that each family receives photos where they prominently appear.

#### Acceptance Criteria

1. WHEN generating personalized albums, THE Album_Generator SHALL create separate collections for bride's family, groom's family, and the couple
2. WHEN creating a family album, THE Album_Generator SHALL prioritize photos where members of that family appear
3. WHEN a person appears in a photo, THE Album_Generator SHALL include that photo in their personalized package
4. WHEN albums are generated, THE Album_Generator SHALL ensure each package contains photos from all wedding events
5. WHEN creating the couple's album, THE Album_Generator SHALL include the highest-rated photos across all events

### Requirement 7: Personalized Thank-You Message Generation

**User Story:** As a couple, I want to automatically generate personalized thank-you messages with relevant photos for each guest, so that I can efficiently express gratitude to all attendees.

#### Acceptance Criteria

1. WHEN generating thank-you messages, THE Message_Generator SHALL create unique personalized text for each guest
2. WHEN a guest appears in photos, THE Message_Generator SHALL attach 2 to 5 photos featuring that guest
3. WHEN creating messages, THE Message_Generator SHALL support Hindi, English, Tamil, Telugu, Bengali, and Marathi languages
4. WHEN no photos of a guest exist, THE Message_Generator SHALL attach general wedding highlight photos
5. WHEN messages are generated, THE ShaadiBaazi_System SHALL format them for WhatsApp, email, and SMS delivery

### Requirement 8: Multi-Format Content Export

**User Story:** As a couple, I want to export wedding content in multiple formats optimized for different platforms, so that I can easily share memories across social media, messaging apps, and print.

#### Acceptance Criteria

1. WHEN exporting photo albums, THE ShaadiBaazi_System SHALL generate PDF format suitable for printing
2. WHEN exporting individual photos, THE ShaadiBaazi_System SHALL provide high-resolution JPEG files
3. WHEN exporting videos, THE ShaadiBaazi_System SHALL provide MP4 format with H.264 encoding
4. WHEN exporting for WhatsApp, THE ShaadiBaazi_System SHALL compress content to reduce file size while maintaining acceptable quality
5. WHEN exporting to Google Photos, THE ShaadiBaazi_System SHALL organize content into albums by event and date
6. WHEN exporting for Instagram, THE ShaadiBaazi_System SHALL format content in 9:16 aspect ratio
7. WHEN exporting for YouTube, THE ShaadiBaazi_System SHALL format content in 16:9 aspect ratio

### Requirement 9: Event Classification and Organization

**User Story:** As a couple, I want the system to automatically organize content by wedding ceremony type, so that I can easily navigate through different events.

#### Acceptance Criteria

1. WHEN photos are uploaded, THE Event_Classifier SHALL categorize them by ceremony type (Mehendi, Sangeet, Haldi, Wedding, Reception)
2. WHEN metadata includes timestamp, THE Event_Classifier SHALL use date and time to determine the event
3. WHEN visual analysis is performed, THE Event_Classifier SHALL use scene characteristics (decorations, attire, activities) to classify events
4. WHEN classification is uncertain, THE Event_Classifier SHALL prompt the user for confirmation
5. WHEN browsing content, THE ShaadiBaazi_System SHALL display photos organized by event with clear visual separation

### Requirement 10: Performance and Scalability

**User Story:** As a platform operator, I want the system to handle large volumes of content efficiently, so that we can serve multiple weddings simultaneously without performance degradation.

#### Acceptance Criteria

1. WHEN processing individual photos, THE ShaadiBaazi_System SHALL complete upload and initial processing within 5 seconds per photo
2. WHEN curating 1000 photos, THE AI_Curator SHALL complete analysis and selection within 2 minutes
3. WHEN processing 1 hour of video, THE Video_Editor SHALL complete editing within 10 minutes
4. WHEN handling a single wedding, THE ShaadiBaazi_System SHALL support 10,000 or more photos
5. WHEN multiple uploads occur, THE Content_Aggregator SHALL handle 500 or more concurrent uploads
6. WHEN serving multiple clients, THE ShaadiBaazi_System SHALL support 100 or more weddings simultaneously
7. THE ShaadiBaazi_System SHALL maintain 99.5% or greater uptime

### Requirement 11: Data Security and Privacy

**User Story:** As a couple, I want my wedding content to be secure and private, so that only authorized people can access our photos and videos.

#### Acceptance Criteria

1. WHEN content is stored, THE ShaadiBaazi_System SHALL encrypt all photos and videos at rest
2. WHEN content is transmitted, THE ShaadiBaazi_System SHALL encrypt all data in transit using TLS 1.2 or higher
3. WHEN a user requests content deletion, THE ShaadiBaazi_System SHALL permanently remove all associated data within 24 hours
4. WHEN sharing content, THE ShaadiBaazi_System SHALL provide privacy controls to restrict access to authorized recipients only
5. WHEN accessing content, THE ShaadiBaazi_System SHALL require authentication via AWS Cognito
6. WHEN storing backups, THE ShaadiBaazi_System SHALL maintain automatic backups with zero data loss guarantee

### Requirement 12: Mobile-First User Experience

**User Story:** As a guest or couple, I want to easily upload and access content from my mobile device, so that I can participate even with limited connectivity.

#### Acceptance Criteria

1. WHEN accessing via mobile, THE ShaadiBaazi_System SHALL provide a responsive interface optimized for mobile screens
2. WHEN scanning QR codes, THE ShaadiBaazi_System SHALL enable one-click access to upload functionality
3. WHEN operating on 3G networks, THE ShaadiBaazi_System SHALL function with acceptable performance
4. WHEN uploads fail due to connectivity, THE ShaadiBaazi_System SHALL queue uploads and retry automatically
5. WHEN viewing content on mobile, THE ShaadiBaazi_System SHALL lazy-load images to optimize bandwidth usage

### Requirement 13: Content Quality Filtering

**User Story:** As a couple, I want the system to automatically remove low-quality photos, so that I only see the best images in my curated albums.

#### Acceptance Criteria

1. WHEN analyzing photos, THE Quality_Analyzer SHALL detect and flag blurry images using sharpness metrics
2. WHEN analyzing photos, THE Quality_Analyzer SHALL detect and flag poorly-lit images using brightness and contrast analysis
3. WHEN analyzing photos, THE Quality_Analyzer SHALL detect and flag images with closed eyes using facial landmark detection
4. WHEN filtering is applied, THE AI_Curator SHALL exclude flagged low-quality photos from curated selections
5. WHEN quality scores are assigned, THE Quality_Analyzer SHALL use a normalized scale from 0 to 100

### Requirement 14: Vendor Content Integration

**User Story:** As a wedding photographer, I want to upload professional photos and videos directly to the couple's collection, so that all content is centralized in one platform.

#### Acceptance Criteria

1. WHEN a vendor is authorized, THE Content_Aggregator SHALL provide dedicated upload credentials
2. WHEN vendors upload content, THE ShaadiBaazi_System SHALL tag it as professional content
3. WHEN professional content is uploaded, THE AI_Curator SHALL prioritize it in curation due to higher expected quality
4. WHEN vendors upload in bulk, THE Content_Aggregator SHALL support batch uploads of 1000 or more files
5. WHEN vendor content is processed, THE ShaadiBaazi_System SHALL preserve original file metadata and EXIF data

### Requirement 15: Guest Management and QR Code Generation

**User Story:** As a couple, I want to generate unique QR codes for guest groups, so that I can track which guests uploaded content and send personalized thank-you messages.

#### Acceptance Criteria

1. WHEN creating guest groups, THE ShaadiBaazi_System SHALL generate unique QR codes for each group (bride's side, groom's side, friends, colleagues)
2. WHEN a QR code is scanned, THE Content_Aggregator SHALL associate uploaded content with the corresponding guest group
3. WHEN content is uploaded via QR code, THE ShaadiBaazi_System SHALL record the uploader's identity for thank-you message generation
4. WHEN QR codes are generated, THE ShaadiBaazi_System SHALL create printable versions for physical display at wedding venues
5. WHEN QR codes are scanned, THE ShaadiBaazi_System SHALL redirect to a mobile-optimized upload page

## Technical Requirements

### AWS Services Architecture

#### TR1: Amazon Rekognition Integration
- Face detection and recognition for organizing photos by person
- Image quality analysis (blur, lighting, composition)
- Emotion detection for identifying joyful moments
- Celebrity recognition (optional for identifying Bollywood guests)

#### TR2: AWS Bedrock (Claude) Integration
- Multi-language invitation generation (6 Indian languages)
- Personalized thank-you message creation
- Content caption generation for social media posts
- Cultural context understanding for regional adaptations

#### TR3: AWS Elemental MediaConvert
- Automated video editing and highlight reel generation
- Multi-format video conversion (9:16, 16:9, square)
- Video compression for WhatsApp and social media
- Audio synchronization and background music integration

#### TR4: Amazon S3
- Primary storage for all photos and videos
- Versioning for backup and recovery
- Lifecycle policies for cost optimization
- Static website hosting for content delivery

#### TR5: Amazon DynamoDB
- User profiles and wedding event metadata
- Face recognition mappings and guest information
- Processing job status and content metadata
- Real-time upload tracking

#### TR6: AWS Lambda
- Serverless processing for photo uploads
- Duplicate detection pipeline
- Event-driven content processing
- Automatic backup triggers

#### TR7: Amazon CloudFront
- Content delivery network for fast access across India
- Cache optimization for frequently accessed photos
- Geographic distribution for low latency

#### TR8: AWS Cognito
- User authentication and authorization
- Guest access management
- Vendor credential management

### Technology Stack
- **Frontend**: React.js (web), React Native (mobile)
- **Backend**: Python with FastAPI or Node.js with Express
- **Database**: Amazon DynamoDB (NoSQL)
- **Storage**: Amazon S3
- **CDN**: Amazon CloudFront
- **Authentication**: AWS Cognito
- **APIs**: RESTful APIs with AWS API Gateway
- **Processing**: AWS Lambda (serverless)
- **Deployment**: AWS Amplify or ECS

### System Architecture
Three-tier architecture:
1. **Presentation Layer**: Web and mobile applications
2. **Application Layer**: Business logic and AI processing
3. **Data Layer**: S3 (media) + DynamoDB (metadata)

Processing Pipeline:
Upload → S3 → Lambda Trigger → Rekognition Analysis → DynamoDB Storage → Bedrock Processing → Album Generation → Multi-Format Export


## Success Metrics

### Time Savings
- **Photo Sorting**: Reduce from 40 hours to under 5 minutes (99%+ time savings)
- **Video Editing**: Reduce from 2 weeks to 10 minutes (99.5%+ time savings)
- **Thank-You Messages**: Generate 200 personalized messages in 2 minutes vs 8 hours manually

### Cost Savings
- **Video Editing**: ₹50,000 → ₹0 (100% savings on professional editing)
- **Album Creation**: ₹15,000 → ₹0 (100% savings on professional album design)
- **Total per wedding**: ₹65,000 → ₹2,999 (95% cost reduction)

### Quality Metrics
- **Photo Curation Accuracy**: 90%+ satisfaction rate with AI-selected photos
- **Duplicate Detection**: 95%+ accuracy in identifying duplicate images
- **Face Recognition**: 90%+ accuracy across varying lighting and angles
- **Video Moment Detection**: Capture 100% of key ceremonies

### Performance Metrics
- **Processing Speed**: 10,000 photos processed in under 10 minutes
- **Upload Throughput**: 500+ concurrent guest uploads supported
- **System Uptime**: 99.5%+ availability during wedding events
- **Content Delivery**: Sub-2-second load times via CloudFront CDN

### Adoption Metrics
- **Guest Participation**: 80%+ of guests upload their photos via QR code
- **Content Coverage**: 70%+ of uploaded photos used in final albums
- **User Satisfaction**: 4.5/5 rating or higher
- **Platform Growth**: Support 100+ weddings in first 3 months post-launch


## Out of Scope (For MVP)

The following features are explicitly excluded from the initial release to maintain focus and meet hackathon timeline:

### Phase 1 Exclusions:
- Live streaming of wedding events
- Video calling features for remote guests
- AR/VR photo booth experiences
- Professional photo editing tools (exposure, color correction, advanced retouching)
- Wedding planning checklist and budget management
- Vendor marketplace and booking system
- Guest RSVP and seating arrangement management
- Wedding registry integration
- Real-time lip-sync for multi-language video dubbing (basic dubbing only)
- AI-generated wedding film storylines (highlight reels only)

### Rationale:
These features, while valuable, are not core to the content management problem we're solving. They can be added in future iterations based on user feedback and market demand.

### Future Roadmap:
- **Phase 2**: Wedding planning tools, vendor marketplace
- **Phase 3**: Advanced video features (storylines, live streaming)
- **Phase 4**: AR/VR experiences, metaverse integration


### Requirement 16: Cultural Intelligence and Regional Adaptation

**User Story:** As a couple from different Indian regions, I want the system to understand and respect both families' cultural traditions, so that content is appropriately organized and presented.

#### Acceptance Criteria

1. WHEN processing content, THE Event_Classifier SHALL recognize regional wedding traditions (North Indian, South Indian, Bengali, Punjabi, Gujarati, Marathi)
2. WHEN organizing by ceremony, THE ShaadiBaazi_System SHALL identify region-specific events (e.g., Oonjal for South Indian, Chooda ceremony for Punjabi)
3. WHEN generating invitations, THE Invitation_Generator SHALL use culturally appropriate language and honorifics based on the selected region
4. WHEN creating albums, THE Album_Generator SHALL ensure all traditional ceremonies from both families are represented
5. WHEN key cultural moments occur (e.g., Kanyadaan, Saptapadi), THE AI_Curator SHALL prioritize these for curation
6. WHEN processing attire, THE Face_Recognition_Engine SHALL handle variations in traditional clothing across different regions (saree styles, turbans, sherwanis)
