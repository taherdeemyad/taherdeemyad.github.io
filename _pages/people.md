<style>
.rapid-people-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 35px 30px;
  max-width: 1500px;
  margin: 30px auto 50px;
}

.rapid-person {
  flex: 0 1 340px;
  text-align: center;
  min-width: 0;
  max-width: 100%;
}

.rapid-person img {
  width: 100%;
  max-width: 230px;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  object-position: center;
  border-radius: 4px;
  display: block;
  margin: 0 auto 14px;
}

.rapid-person h3 {
  font-size: 1.05em;
  color: #17324d;
  margin: 8px 0 5px;
  padding: 0;
  border: none;
  line-height: 1.3;
}

.rapid-person p {
  font-size: 0.85em;
  line-height: 1.5;
  color: #555;
  margin: 0;
}

.rapid-section-title {
  color: #17324d;
  max-width: 1500px;
  margin: 35px auto 20px;
  text-align: center;
}

/* Responsive layout */
@media screen and (max-width: 1200px) {
  .rapid-person {
    flex: 0 1 calc((100% - 60px) / 3);
  }
}

@media screen and (max-width: 900px) {
  .rapid-person {
    flex: 0 1 calc((100% - 30px) / 2);
  }
}

@media screen and (max-width: 600px) {
  .rapid-people-grid {
    gap: 25px 15px;
  }

  .rapid-person {
    flex: 0 1 calc((100% - 15px) / 2);
  }

  .rapid-person h3 {
    font-size: 0.95em;
  }
}
</style>
