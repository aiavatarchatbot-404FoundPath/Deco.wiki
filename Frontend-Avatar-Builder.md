# Frontend Avatar Builder
## High-Level Purpose
The Frontend Avatar Builder lets users create, customize, and preview 3D avatars using Ready Player Me integration for use in chat interactions. This component provides a comprehensive avatar creation experience with real-time 3D rendering and seamless integration with the chat system.
## Key Features
### Avatar Creation Options
- **Base Selection**: Choose between 'Adam' or 'Eve' base models
- **Randomization**: Generate random avatar configurations for quick setup
- **Custom Creation**: Full customization starting from base models
### Appearance Customization
- **Hairstyles**: Wide selection of hair options and colors
- **Skin Tone**: Diverse range of skin tones and complexions
- **Outfits**: Clothing, accessories, and style options
- **Facial Features**: Eyes, nose, mouth, and other facial customizations
- **Color Palettes**: Comprehensive color selection tools
### Technical Features
- **Live 3D Rendering**: Real-time preview using React Three Fiber and GLTF loader
- **Preview Modes**: View avatar in different chat moods and environments
- **Image Upload**: Upload/replace avatar images via the builder interface
- **Frontend Validation**: Input validation for colors, names, and configurations
### Accessibility & UX
- **Keyboard Navigation**: Full keyboard accessibility support
- **High Contrast**: Accessibility-compliant color contrast ratios
- **A11y Buttons**: Screen reader compatible interactive elements
- **Responsive Design**: Works across desktop, tablet, and mobile devices
### Save & Storage Options
- **Anonymous Users**: Save to `/api/temp-avatars` for session-based storage
- **Logged-in Users**: Save to `profiles.rpm_companion_url` for persistent storage
- **Avatar Promotion**: Support for promoting temporary avatars on account creation
## Typical User Flow
```
User Access → Avatar Builder UI → Customize Avatar → Preview Changes → Save Avatar (Anonymous/Profile) → Start Chat with Avatar
```
### Detailed Flow Steps
1. **Entry**: User navigates to avatar builder
2. **Base Selection**: Choose Adam/Eve or randomize
3. **Customization**: Adjust appearance, clothing, accessories
4. **Preview**: View avatar in 3D with different environments
5. **Validation**: Frontend validates all inputs
6. **Save Decision**: Choose anonymous (temp) or profile save
7. **Chat Integration**: Navigate to chat with custom avatar link
## System Architecture
```mermaid
%%-- Avatar Builder System Flow --%%
%%-- This diagram shows the complete user journey through the avatar builder --%%
flowchart LR
    %% Main user flow
    User[User] --> AvatarUI[Avatar Builder UI]
    
    %% Base selection step
    AvatarUI --> BaseSelect[Base Selection]
    BaseSelect --> |Choose Adam or Eve| CustomPanel[Customization Panel]
    
    %% Customization step
    CustomPanel --> |Adjust appearance, outfits, colors| Preview[3D Preview]
    
    %% Preview and save step
    Preview --> |View real-time changes| SaveAvatar[Save Avatar]
    
    %% User type decision - anonymous or logged in
    SaveAvatar --> UserType{User Type?}
    UserType --> |Anonymous| TempStorage[/api/temp-avatars]
    UserType --> |Logged In| ProfileStorage[profiles.rpm_companion_url]
    
    %% Both paths lead to chat
    TempStorage --> StartChat[Start Chat with Avatar]
    ProfileStorage --> StartChat
    
    %% Styling for clarity
    classDef userNode fill:#e1f5ff,stroke:#0066cc,stroke-width:2px
    classDef processNode fill:#fff4e6,stroke:#ff9800,stroke-width:2px
    classDef storageNode fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px
    classDef decisionNode fill:#ffebee,stroke:#f44336,stroke-width:2px
    
    class User,StartChat userNode
    class AvatarUI,BaseSelect,CustomPanel,Preview,SaveAvatar processNode
    class TempStorage,ProfileStorage storageNode
    class UserType decisionNode
```
## Integration Points
### API Integration
- **[API Avatars](API-Avatars)**: Handles avatar save/promote operations
- **Temp Avatars Endpoint**: `/api/temp-avatars` for anonymous users
- **Profile Updates**: Direct integration with user profiles
### Data Model Integration
- **[Data Model](Data-Model)**: Avatar configurations stored in Supabase
- **Session Management**: Temporary avatar data handling
- **User Profiles**: Persistent avatar storage for registered users
### Chat Interface Integration
- **[Chat Interface](Chat-Interface)**: Seamless transition from builder to chat
- **Avatar Parameters**: Custom URL parameters for avatar selection
- **Real-time Updates**: Avatar changes reflected in active chats
## Privacy & Data Handling
### Data Storage Policy
- **Opt-in Storage**: Avatars only stored after explicit user action (save or promote)
- **Session-based Anonymous**: Temporary storage for anonymous users
- **GDPR Compliance**: Full compliance with data protection regulations
- **Data Retention**: Clear policies for avatar data lifecycle
### User Control
- **Delete Options**: Users can remove saved avatars
- **Export Features**: Avatar configuration export capabilities
- **Privacy Settings**: Granular control over avatar visibility
## Best Practices & Tips
### Photo Upload Specifications
- **Recommended Resolution**: 512x512 pixels minimum
- **File Formats**: JPG, PNG, WebP supported
- **File Size**: Maximum 5MB per image
- **Aspect Ratio**: Square format preferred for best results
### Browser Support
- **Modern Browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **WebGL Support**: Required for 3D rendering
- **Hardware Acceleration**: Recommended for smooth performance
### Troubleshooting
- **Avatar Reset**: "Reset to Default" button for quick restoration
- **Cache Clearing**: Browser cache refresh for update issues
- **Performance**: Reduce preview quality on slower devices
- **Compatibility**: Fallback options for unsupported browsers
### Development Tips
- **Component Testing**: Unit tests for all customization components
- **Performance Monitoring**: Track 3D rendering performance
- **Error Handling**: Graceful degradation for API failures
- **Accessibility Testing**: Regular a11y audits and testing
## Technical Implementation Notes
### Frontend Stack
- **React**: Component-based UI architecture
- **React Three Fiber**: 3D rendering and scene management
- **Ready Player Me SDK**: Avatar generation and customization
- **GLTF Loader**: 3D model loading and processing
### State Management
- **Local State**: Component-level avatar configuration
- **Session Storage**: Temporary avatar data persistence
- **API Integration**: Synchronization with backend services
### Performance Considerations
- **Lazy Loading**: On-demand asset loading
- **Texture Optimization**: Compressed textures for faster loading
- **Memory Management**: Proper cleanup of 3D resources
- **Progressive Enhancement**: Core functionality without 3D support
---
**Related Pages:**
- [API Avatars](API-Avatars) - Backend avatar management
- [Data Model](Data-Model) - Database schema and relationships
- [Chat Interface](Chat-Interface) - Avatar integration in chat