
/* Smooth hover animations */

.feature {
  opacity: 0.65;
  transform: translateY(12px);
  transition: opacity 0.6s ease, transform 0.6s ease,
              border-color 0.6s ease, box-shadow 0.6s ease;
}

.feature:hover {
  opacity: 1;
  transform: translateY(-8px);
  border-color: #d8b15e;
  box-shadow: 0 12px 35px rgba(216, 177, 94, 0.12);
}

.feature h3,
.feature p {
  transition: opacity 0.7s ease, transform 0.7s ease;
}

.feature p {
  opacity: 0.55;
  transform: translateY(8px);
}

.feature:hover p {
  opacity: 1;
  transform: translateY(0);
}

button {
  transition: all 0.4s ease;
}

button:hover {
  background: #f0d18c;
  transform: scale(1.05);
}
