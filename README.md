# Drupal Portfolio Backend

A headless CMS backend built with Drupal 11 for a school project, providing content management and API endpoints for architectural projects, vector design, web design, and photography.

## Project Overview

This backend system demonstrates the use of Drupal 11 as a headless CMS, managing creative content without any frontend presentation layer. The system provides structured data through RESTful API endpoints, showcasing how modern content management systems can serve multiple frontend applications and platforms.

## Live Demo

- **Development URL**: http://drupalportfolio.lndo.site/
- **HTTPS URL**: https://drupalportfolio.lndo.site/

## Technology Stack

- **CMS**: Drupal 11 (Headless)
- **PHP**: 8.3
- **Database**: MariaDB 10.6
- **Web Server**: Apache
- **Development Environment**: Lando
- **File Storage**: Local filesystem
- **API**: RESTful endpoints

## Project Structure

```
drupal_portfolio/
├── web/                          # Drupal web root
│   ├── sites/default/files/      # File uploads and media
│   │   ├── 2025-10/             # Project images and assets
│   │   └── inline-images/        # Inline content images
│   └── core/                     # Drupal core files
├── vendor/                       # Composer dependencies
├── .lando.yml                    # Lando configuration
└── composer.json                 # PHP dependencies
```

## Content Types

This headless CMS showcases four main categories of creative work:

### Architectural Projects
- **Demera** - Architectural visualization project
- **Residence** - Residential design with 3D floor plans
- **Zelephant** - Creative architectural concept

### Vector Design
- **Portfolio** - Personal branding and vector graphics
- **Yegenna Chewata** - Cultural design and vector illustrations

### Web Design
- **Portfolio** - Web design and user interface projects
- **Responsive Design** - Mobile and desktop web solutions

### Photography
- **Project Documentation** - Architectural photography
- **Portfolio Images** - Professional photography work
- **Visual Storytelling** - Creative photography projects

## Getting Started

### Prerequisites
- Docker Desktop
- Lando CLI
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd drupal_portfolio
   ```

2. **Start the development environment**
   ```bash
   lando start
   ```

3. **Access the site**
   - Open http://drupalportfolio.lndo.site/ in your browser
   - Admin access available at /user/login

### Database Setup

The project includes a pre-configured database with sample content. The database is automatically set up when you start the Lando environment.

```bash
# Clear cache if needed
lando drush cache:rebuild
```

## Content Management

### Adding New Projects

1. Navigate to **Content** → **Add content** → **Projects**
2. Fill in project details:
   - **Title**: Project name
   - **Body**: Project description
   - **Images**: Upload project images
   - **Category**: Select project category

### API Endpoints

The headless CMS provides RESTful API endpoints for content consumption:
- **Projects API**: `/jsonapi/node/projects`
- **Media API**: `/jsonapi/media/image`
- **File API**: `/jsonapi/file/file`

### File Management

- **Images**: Uploaded to `sites/default/files/2025-10/`
- **File Types**: Supports JPG, PNG, WebP, GIF
- **File Size**: Configured for high-resolution images
- **API Access**: Files accessible via REST API

## Development Commands

```bash
# Start the environment
lando start

# Stop the environment
lando stop

# Restart services
lando restart

# Clear Drupal cache
lando drush cache:rebuild

# Access database
lando mysql

# Run Drush commands
lando drush <command>
```

## Headless CMS Features

This backend system provides:
- RESTful API endpoints for content consumption
- JSON:API compliant responses
- Content management without frontend dependencies
- File and media management through API
- Structured data for frontend applications

## Security

- Regular security updates
- File upload restrictions
- User access controls
- Secure file storage
- API authentication

## Performance

- Optimized images (WebP format)
- Caching enabled
- CDN-ready file structure
- Database optimization
- API response caching

## School Project Context

This project demonstrates:
- Drupal 11 as a headless CMS
- RESTful API development
- Content management systems
- Database design and management
- File handling and media management

## Contact

**Developer**: Binyam Angamo
**Email**: binyam.angamo@gmail.com
**Project URL**: http://drupalportfolio.lndo.site/

## License

This project is for educational purposes as part of a school assignment. All content and designs are original work.

---

*Built using Drupal 11 and Lando for educational purposes*
