FROM refactored-spoon-preload:latest

# --- 4. SETUP WORKSPACE ---
WORKDIR /workspace

# Copy main project
COPY pipeline_service /workspace

# Expose ports
EXPOSE 10006 8095

# Run the start.sh script
CMD ["./start.sh"]