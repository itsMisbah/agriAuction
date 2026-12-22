# 🌾 AgriAuction — Direct Farmer-to-Buyer Auction Platform

## 📖 Problem Statement

In Pakistan, farmers often receive a smaller share of the final selling price due to multiple middlemen. AgriAuction aims to eliminate these intermediaries by allowing farmers to list their crops at a base price while buyers place competitive bids. The highest bidder wins the auction directly.

---

## ✨ Key Features

- **Role-based registration** : Users select Farmer or Buyer role before signing up
- **Role Based Access Management** : Only farmer can list crops and edit and only buyer can bid crops and check marketplace
- **Google OAuth2 & JWT** : Social login using `django-allauth` and implement JWT Authentication
- **Automation expiry logic for crop** : Apply automation for winner announce and expire the crop
- **Validation in bidding** : Validat bid to ensure it must be greater then current highest bid


## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Django 4.2 |
| API | Django REST Framework, SimpleJWT |
| Auth | django-allauth (Google OAuth2), Custom Signals |
| Database | PostgreSQL (production), SQLite (development) |
| Frontend | HTML, Bootstrap 5, Bootstrap Icons |
| Deployment | Render |
| API Docs | drf-spectacular (Swagger UI) |


## ⚙️ Local Setup

### Prerequisites
- Python 3.11+
- PostgreSQL
- Git

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/itsMisbah/agriAuction.git
cd agri-auction

# 2. Create and activate virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create .env file
cp .env.example .env
# Fill in your values (see Environment Variables section)

# 5. Run migrations
python manage.py migrate

# 6. Create superuser
python manage.py createsuperuser

# 7. Run server
python manage.py runserver
```

**Live Demo**: [https://agrifarma.up.railway.app](https://agrifarma.up.railway.app)

## 👩‍💻 Author

Built by **[Misbah Shahzadi]**
- GitHub: [@itsMisbah](https://github.com/itsMisbah)
- LinkedIn: [linkedin.com/in/misbah-shahzadi](https://linkedin.com/in/misbah-shahzadi)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
